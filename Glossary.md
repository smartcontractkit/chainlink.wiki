### Adapter

Core functionality offered by the node (see also, [external adapter](#external-adapter)).

- [Bridge](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-Bridge)
- [Copy](https://github.com/smartcontractkit/chainlink/wiki/Adapters#copy)
- [HTTPGet](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-HTTPGet)
- [HTTPPost](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-HTTPPost)
- [JSONParse](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-JSONParse)
- [EthBytes32](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-EthBytes32)
- [EthInt256](https://github.com/smartcontractkit/chainlink/wiki/Adapters#ethint256)
- [EthUint256](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-EthUint256)
- [EthTx](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-EthTx)
- [Multiply](https://godoc.org/github.com/smartcontractkit/chainlink/adapters#hdr-Multiplier)
- NoOp
- NoOpPend

### Answer

The result produced from an oracle service, after aggregation. 

### Assignment

V1 spec of a [JobSpec](#jobspec) which was used by the [Ruby Node](https://github.com/smartcontractkit/chainlink-ruby).

### Bridge

Bridge is the technical term for an [external adapter](#external-adapter) used within the node's API. When you add a "Bridge Type" to the node, you are adding a link to the external adapter.

### Consumer

A Smart Contract which uses the services of an oracle to receive an Answer.

### External Adapter

[External adapters](https://github.com/smartcontractkit/chainlink/wiki/External-Adapters) are what make Chainlink easily extensible, providing simple integration of custom computations and specialized APIs.
A Chainlink node communicates with external adapters via a simple REST API.

### Function Selector

A [function selector](https://solidity.readthedocs.io/en/develop/abi-spec.html#function-selector) is the first four bytes of the call data for a function call and specifies the function to be called.

### Initiator

Starts the [JobSpec](#jobspec). 

Available [initiators](https://godoc.org/github.com/smartcontractkit/chainlink/store/models#pkg-constants) are:

- runlog
- specandrun
- cron
- ethlog
- runat
- web

### Job

This term is usually used as short-hand for a [JobSpec](#jobspec).

#### JobRun

The [run](#run) of a job's execution, tracks multiple [TaskRuns](#taskrun).

#### JobSpec

The JobSpec is the definition for what [initiates](#initiator) a job and [tasks](#task) to perform. The complete JobSpec includes parameters which determine off-chain actions (tasks), and on-chain requirements (deposit, payment, response time, etc.).

### Oracle 

Entity which connects computations on blockchains with off-chain resources. Typically made up of two components: the Oracle Node (off-chain) and the Oracle Contract (on-chain).

#### Oracle Contract

The on-chain component of an Oracle. The Oracle Contract is the interface through which Consuming Contracts pass and receive data with off-chain resources.

#### Oracle Node

The off-chain component of an Oracle.

### Requesting Contract

A Smart Contract which initiates the request for external data.

### Run

The node executing on some specification is referred to as a run. A run can mean a [JobRun](#jobrun) or a [TaskRun](#taskrun).

### Task

This term is usually used as short-hand for a [TaskSpec](#taskspec)

#### TaskSpec

The TaskSpec is the definition for the individual task to be performed within the [job pipeline](https://github.com/smartcontractkit/chainlink/wiki/Job-Pipeline).

#### TaskRun

The result of the individual task's execution.

A TaskRun may have the following [statuses](https://godoc.org/github.com/smartcontractkit/chainlink/store/models#pkg-constants):

- in_progress
- pending_confirmations
- pending_bridge
- errored
- completed