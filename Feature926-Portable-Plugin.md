# Feature 926: Portable Plugin

- Status: Design
- Author: Jiyong Huang
- Co-author: Rocky Jin
- Discussion: <https://github.com/lf-edge/ekuiper/issues/765>

## Requirement

## Motivation

Currently we support source, sink and function plugin with **native** go plugin system. There are some limitations in Go plugin system which makes it hard to deploy. It has a very strict compile environment limitation: the plugin must build with the same Go version, dependency version/path, os, source code version etc. This makes it very hard to migrate to a different running environment. Which means the user will need to rebuild the plugin when upgrading eKuiper version or even running in another production environment. The built plugin is nearly unmigratable.

Thus, we would like to offer another "portable" plugin solution for users to:

1. Build once and run for all environment. The plugin will only need to rebuild when there are breaking changes in eKuiper plugin interface which is very infrequent.
2. Cross language support. Allow to compose the plugin with various programming languages.
3. Unify API between native and portable plugin. This means we need to communicate both control and data info between eKuiper and plugin.
> One questions is that is it necessary to keep the same interface for different languages? For example, some of value in context object is not useful & not necessary in other languages?

4. Dynamic loading/unloading plugins without need to restart eKuiper main process.

### Survey

The plugin can run in-process or in a separate process. Native plugin is the official and nearly only in-process solution. The portable plugin must be a separate process. Separate process solution also have at least two types:

1. rpc based plugin, typically [hashicorp goplugin](https://github.com/hashicorp/go-plugin).
2. mq based plugin

Hashicorp go-plugin seems promising is vastly used. Rpc based plugin is better at handling control message than data processing. Considering eKuiper plugin's scenario, they all use in a streaming environment which is data centric and require a long connection. It is more suitable to use mq based solution.

## Design

### Architecture

Take source plugin as an example. Main program will invoke the plugin when needed by os.exec and sending the context as the argument and they will establish the data and control pipeline through MQ. The connection will retain until a stop control signal is received from the main program. Source plugin can then keep feeding data to MQ data pipeline and finally go into the rules.

![arch](portable_source_arch.png)

### Usage

The steps to create plugin is similar to current native plugin.

1. Develop the plugin with SDK.
2. Build or package the plugin depending on the programing language.
3. Register the plugin by eKuiper file/REST/CLI.

#### Develop

We will provide SDK for all mainstream language. Take Golang as an example, the development in Golang will very much like the native API. Below is a sample source plugin which will feed the hardcoded json data to the eKuiper. The plugin development is almost the same as native plugin which implements ths source interface. The only difference will be the export section. For the portable plugin, each plugin will be run as a seperate process, so it will need a main function and call the `start` function provided by the SDK.

In the portable version, the context may not be able to provide exactly the same funtionality such as state storage. Need to investigate more.

> state storage APIs should be provided in SDK as well? Possibly the native Go state lib should expose external interfaces (such as rpc interface), so that the different language API could support them. - Rocky

```go
package main

import (
 "fmt"
 "os"
 "playground/mqPlugin/sdk"
 "playground/mqPlugin/sdk/api"
 "time"
)

var data = []map[string]interface{}{
 {
  "color": "red",
  "size":  3,
  "ts":    1541152486013,
 },
 {
  "color": "yellow",
  "size":  2,
  "ts":    1541152487013,
 },
 {
  "color": "blue",
  "size":  1,
  "ts":    1541152488013,
 },
}

type json struct {
}

func(s *json) Open(ctx api.StreamContext, consumer chan<- api.SourceTuple, _ chan<- error) {
 ctx.GetLogger().Infof("Start json source for rule %s", ctx.GetRuleId())
 ticker := time.NewTicker(1 * time.Second)
 c := 0
 for{
  select {
  case <- ticker.C:
   select{
   case consumer <- api.NewDefaultSourceTuple(data[c], nil):
    c = (c+1)%len(data)
   case <- ctx.Done():
   }
  case <- ctx.Done():
   ticker.Stop()
  }
 }
}

func(s *json)  Configure(dataSource string, config map[string]interface{}) error {
 fmt.Printf("received datasource %s, config %+v", dataSource, config)
 return nil
}

func(s *json) Close(ctx api.StreamContext) error {
 ctx.GetLogger().Infof("Closing json source")
 return nil
}

// The only difference is in the export
func main(){
 sdk.Start(os.Args, &json{})
}
```

#### Build or package

This step will be much more simplified. It depends on programing language for how to package. Just make sure the packaged file is executable.

For golang written plugin, just use `go build` exactly the same as build a common program and package the built executable.

### Implementation

The implementation will include two parts.

1. SDK for various languages
   1. Define the interfaces
   2. Implement the runtime
      1. Context parsed from command line argument
      2. Establish data pipeline as mq client
      3. Establish control pipeline and handle control signals as mq client

The MQ must be small and embeddable, so brokerless MQ is a good option. We have two options zeromq and [mangos](https://github.com/nanomsg/mangos). I have done some initial prototype with mangos. By embedding it, the footprint is increased less than 1MB and it is written in pure Golang. Additionally, it supports all OS including Windows and all mainstream programing language client.
