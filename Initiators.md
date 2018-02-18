Initiators are the entry points for ChainLink’s job pipeline. When a job is created its initiators are explicitly declared. ChainLink initially supports five initiator types: RunLog, Web, Cron, EthLog, and RunAt. When specifying an initiator, the `type` value is case insensitive.

## RunLog

RunLog is the easiest initiator to use when integrating ChainLink with on-chain contracts. It works similarly to EthLog, but adds some helpful glue in to stitch together the off-chain job with the on-chain contracts.

When a RunLog job is created, ChainLink begins watching the blockchain for any log events that include that job’s ID. If any of the events that come back match the log event signature of the ChainLink oracle contract, then the ChainLink node parses the data out of that log and passes it into a new log run.

### RunLog Parameters

RunLog initiators take an optional `address` parameter. The `address` parameter is optional, and takes an Ethereum address. By adding the `address` parameter, you make the event filter of the RunLog initiator more restrictive, only listening for events from that address, instead of any address.

## Web

The `Web` initiator enables jobs to be triggered via web requests, specifically `POST`s to `/jobs/:jobID/runs`. Requests coming in to create new job runs must be authenticated.

### Web Parameters

The Web initiator currently takes no parameters.