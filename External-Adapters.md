External adapters are how ChainLink allows for easy integration of custom computations and specialized APIs. External adapters are adapters that run as services which the core of the ChainLink node communicates with via a simple API.

## Defining External Adapters

External adapters are added to the Chainlink node first by creating a bridge type. Bridges define the task type's name and URL of the external adapter which will run that task type. When a task type is received that is not one of the core adapters, the node will search for a bridge type with that name, creating a bridge to your external adapter. Task type names are case insensitive.

[Example JSON for creating a bridge type](https://github.com/smartcontractkit/chainlink/blob/master/internal/fixtures/web/create_random_number_bridge_type.json):
```JSON
{ "name": "randomNumber", "url": "http://localhost:3000/randomNumber" }
```

[Example JSON for running a bridge type](https://github.com/smartcontractkit/chainlink/blob/master/internal/fixtures/web/runlog_random_number_job.json):
```JSON
{
  "initiators": [{"type": "runLog"}],
  "tasks": [{"type": "randomNumber"}]
}
```

## Using the Copy adapter with an External Adapter

The [Copy](https://github.com/smartcontractkit/chainlink/wiki/Adapters#copy) adapter allows for the same functionality of the [JSONParse](https://github.com/smartcontractkit/chainlink/wiki/Adapters#jsonparse) adapter but for getting data from the external adapter's response.

For example, if an adapter returns JSON data like what is below:

```JSON
{
    "firstValue": "SomeValue",
    "details": {
        "close": "100",
        "open": "110",
        "current": "111"
    },
    "other": "GetData"
}
```

And you wanted the value in the field "open", you could have a spec like the one below, and the value at "open" will be passed on to the next adapter in the task pipeline.

```JSON
{
    "initiators": [
        { "type": "RunLog" }
    ],
    "tasks": [
        { "type": "MyExternalAdapter" },
        { "type": "copy",
          "copyPath": ["details", "open"] },
        { "type": "EthInt256" },
        { "type": "EthTx" }
    ]
}
```

## Adding an External Adapter via API

Run the following command:

```shell
chainlink bridge '{"name":"randomNumber","url":"http://localhost:3000/randomNumber"}'
```

Or POST to `/v2/bridge_types`:

```shell
curl -u chainlink:twochains -X POST -H 'Content-Type: application/json' -d '{"name":"randomNumber","url":"http://localhost:3000/randomNumber"}' http://localhost:6688/v2/bridge_types
```

`"name"` should be unique to the local node, and `"url"` should be the URL of your external adapter, whether local or on a separate machine.

Output should return the JSON given:

```shell
{"name":"randomnumber","url":"http://localhost:3000/randomNumber"}
```

And the node will log the following:

```shell
{"level":"info","ts":1518531822.179224,"caller":"web/router.go:50","msg":"Web request","method":"POST","status":200,"path":"/v2/bridge_types","query":"","body":"{\"name\":\"randomNumber\",\"url\":\"http://localhost:3000/randomNumber\"}","clientIP":"127.0.0.1","comment":"","servedAt":"2018/02/13 - 14:23:42","latency":"1.623398ms"}
```