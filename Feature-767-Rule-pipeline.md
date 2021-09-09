## Design Proposal

Currently, we already have a memory sink to eat the sink result. We can use it as a bridge for different rules to form a pipeline by adding a memory source to read from the sink. Memory sink/source can be a global instance in eKuiper runtime to:

1. Bridge data between rules to realize a rule pipeline
2. Aggregate the processed data of different rules into a sink to achieve global data aggregation

### Usage

- In the the first rule as publisher, add the sink like:
> ```json
> {
>   "memory": {
>         "id": "memory-1",
>         "topic": "devices/result",
>         "retained": false
>       }
> }
> ```

- In the second rule as the subscriber, read the stream of memory type
> ```sql
> demo (
> 		...
> 	) WITH (TYPE="memory", DATASOURCE="devices/result", ID="memory-1", CONF_KEY="demo");
> ```

### Considered features

* Topic in the memory bridge to allow pub/sub of data. Should be mqtt compliant.
* Avoid OOM or other memory consumption problem