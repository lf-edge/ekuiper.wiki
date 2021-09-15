# Feature 936  Standalone connection pool
 - Status: Design
 - Author: Jianxiang Ran
 - Co-author: Rocky Jin
 - Discussion: https://github.com/lf-edge/ekuiper/issues/936

## Motivation
As data process middleware, eKuiper must exchange data with other components. In eKuiper, we use ``Source`` to represent the data input and ``Sink`` for the data output. In some cases, ``Source`` and ``Sink`` need share the same connection:
 - Mqtt source and mqtt sink across all rules may want to use the same mqtt connection
 - There is no way for EdgeX Sink to connect to secure redis. This could be a way to reuse the connection with Source 

## Survey
At existing implement, Source and Sink set up and hold the client instances by themselvs. We can introduce a ``client-manager`` entity to maintain different client instances. Since the client instance are thread-safe, it can be used by different Sources and Sinks at the same time.
### TODO add a picture here
    

## Design
``client-manager`` is a key-value storage for client instances: connection type (mqtt or edgeX) and connection selector's combination as key, client instances as values.
connection type: different Source/Sink types, like EdgeX, MQTT
connection selector: user can configure Source or Sink address by choosing different endpointURL.
### TODO add a picture here

The ``client-manager`` must have these capabilities:
- builder function to build different client types according to the connection type and configure key
- get the unique connection by the connection type and connection key
- when all Sink and Source have no reference to a specific connection, should close it

``client-manager`` should provide the following APIs:           

```golang
        // called anytime when need the client
	GetConnection(connectionType string, configKey strgin) (interface{}, error)

	// called when this source/sink exit 
	ReleaseConnection(connectionType string, configKey strgin) error
```

When Source or Sink assigned connection key, Source/Sink need get connection from ``client-manager``; otherwise, just init the connection by itself.


## UseCase Example
  In this example, user need MQTT as the Source and Sink. He need do the these steps:
  1. write custom configure items under configuration file's connection part. In this example, we will use mqtt connection and ``mqtt_config1`` item.

``` yaml
mqtt:
  mqtt_config1: 
      servers: [tcp://127.0.0.1:1883]
      username: user1
      password: 123456

  mqtt_config2:
    servers: [ tcp://127.0.0.2:1883]
    username: user2
    password: 12345678
```
  2. create stream and specify ``CONF_KEY=mqtt_config1``. This will let Source use mqtt and mqtt_config1's configuration to connect
``` shell
  demo (
		USERID BIGINT,
		FIRST_NAME STRING,
		LAST_NAME STRING,
		NICKNAMES ARRAY(STRING),
		Gender BOOLEAN
	) WITH (DATASOURCE="test/", FORMAT="JSON", TYPE="mqtt", CONF_KEY="mqtt_config1");

``` 
  3. create actions and specify ``CONF_KEY=mqtt_config1``. This will let Source use mqtt and mqtt_config1's configuration to connect
``` shell
  "mqtt": {
        "CONF_KEY": "mqtt_config1",
        "server": "ssl://xyz-ats.iot.us-east-1.amazonaws.com:8883",
        "topic": "devices/result",
        "qos": 1,
        "clientId": "demo_001",
        "certificationPath": "keys/d3807d9fa5-certificate.pem",
        "privateKeyPath": "keys/d3807d9fa5-private.pem.key", 
        "insecureSkipVerify": false,
        "retained": false
      }
```
 4. 


  
   


## Management

### configure model
recommand configuration file layout
```
   etc/sources   
   etc/sinks
  
```

```

 
