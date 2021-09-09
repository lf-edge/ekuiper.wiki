## Design Proposal

Currently, we already have a memory sink to eat the sink result. We can use it as a bridge for different rules to form a pipeline by adding a memory source to read from the sink. Memory sink/source can be a global instance in eKuiper runtime to:

1. Bridge data between rules to realize a rule pipeline
2. Aggregate the processed data of different rules into a sink to achieve global data aggregation

### Usage

- In the the first rule as publisher, add the sink like:
```json
{
  "rules": [
	 	{
			"id": "rule1",
			"sql": "SELECT a, b as c FROM demo",
		},
		{
			"id": "rule2",
			"sql": "SELECT a, c FROM rule1",
			"from": "rule1"
		},
		{
			"id": "rule3",
			"sql": "SELECT a FROM rule2",
			"from": "rule2"
		}
	],
	"actions": [
	    {
	      "log": {}
	    },
	    {
	      "mqtt": {
	        "server": "tcp://127.0.0.1:1883",
	        "topic": "demoSink"
	      }
	    }
	]
}
```
This definition will create all sql operators and connect them via source/sink elements.

### Memory sink/source
In order to connect certain sql operators there there is need for an inmemory data structure which can serve as source or sink. 

### Considered features

* Topic in the memory bridge to allow pub/sub of data. Should be mqtt compliant.
* Avoid OOM or other memory consumption problem