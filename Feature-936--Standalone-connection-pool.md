# Feature 936  Standalone connection pool
 - Status: Design
 - Author: Jianxiang Ran
 - Co-author: Rocky Jin
 - Discussion: https://github.com/lf-edge/ekuiper/issues/936

## Requirement
## Motivation
As data process middleware, eKuiper must exchange data with other entities. In eKuiper, we have ``Source`` and ``Sink`` to do the data input and output work. Both ``Source`` and ``Sink`` need think about data transport and authentication with other entities, for example eKuiper needs get raw data from mqtt broker, after processing, it needs send out the processed data to a HTTP Server. In this case, ``Source`` needs do the mqtt connection and authentication work, as for the ``Sink``, it needs do the http connection and authentication work.

However, in some cases both ``Source`` and ``Sink`` are the same type, which means eKuiper can only set up a conneciton which ``Source`` and ``Sink`` can reuse. Here are two examples:
 - mqtt source and mqtt sink across all rules may want to use the same mqtt connection
 - There is no way for EdgeX sink to connect to secure redis. This could be a way to reuse the connection with source 

## Survey
At existing implement, Source and Sink are different instances even though they are same kind. 
 
Source need implements these methods
 ```golang
    type Source interface {
	 //Should be sync function for normal case. The container will run it in go func
	 Open(ctx StreamContext, consumer chan<- SourceTuple, errCh chan<- error)
	 //Called during initialization. Configure the source with the data source(e.g. topic for mqtt) and the properties
	 //read from the yaml
	 Configure(datasource string, props map[string]interface{}) error
	 Closable
   }
 ```
Sink need implements these methods
```golang
   type Sink interface {
	//Should be sync function for normal case. The container will run it in go func
	Open(ctx StreamContext) error
	//Called during initialization. Configure the sink with the properties from rule action definition
	Configure(props map[string]interface{}) error
	//Called when each row of data has transferred to this sink
	Collect(ctx StreamContext, data interface{}) error
	Closable
    }

```

## Design
Add a new interface for connection reuse case , and all buildin source/sink rewrite with the new interface. 
For legancy source sink plugin, do not support connection reuse. Need think about how to support the new interface and legancy ones

The interface just like this

```golang
   type EKuiperClient interface {
        //Called during initialization.
	Configure(props map[string]interface{}) error

	//Should be sync function for normal case. 
	Connect(ctx StreamContext) error
	
	//Called when each row of data has transferred to this sink
	Receive(ctx StreamContext, consumer chan<- SourceTuple, errCh chan<- error) error

        //Called when each row of data has transferred to this sink
        Send(ctx StreamContext, data interface{}) error

	Closable
    }
```
## Use cases
Both Source and Sink are mqtt connections

### case1
|  configure   | properties  | mqtt client numbers |
|  ----  | ----  |----  |
| create mqtt stream  demo1  | share stream: false | 0 |
| create rule1 reference demo1  | share connection: true | 1 |
| create rule2 reference demo1  | share connection: true | 2 |
| create rule3 reference demo1  | share connection: true | 3 |

### case2
|  configure   | properties  | mqtt client numbers |
|  ----  | ----  |----  |
| create mqtt stream  demo1  | stream: false | 0 |
| create rule1 reference demo1  | share connection: false | 2 |
| create rule2 reference demo1  | share connection: false | 4 |
| create rule3 reference demo1  | share connection: false | 6 |

### case3
|  configure   | properties  | mqtt client numbers |
|  ----  | ----  |----  |
| create mqtt stream  demo1  | stream: shared | 0 |
| create rule1 reference demo1  | share connection: true | 1 |
| create rule2 reference demo1  | share connection: true | 1 |
| create rule3 reference demo1  | share connection: true | 1 |


### case4
|  configure   | properties  | mqtt client numbers |
|  ----  | ----  |----  |
| create mqtt stream  demo1  | share stream: shared | 0 |
| create rule1 reference demo1  | share connection: false | 2 |
| create rule2 reference demo1  | share connection: false | 3 |
| create rule3 reference demo1  | share connection: false | 4 |




## Management


 
