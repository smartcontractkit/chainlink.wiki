A [Job Specification](https://docs.chain.link/docs/job-specifications) is primarily made up of two parts: [Initiators](https://github.com/smartcontractkit/chainlink/wiki/Initiators) and [Tasks](https://github.com/smartcontractkit/chainlink/wiki/Adapters). Tasks define *what* work is done and in what order. Initiators define *when* work should be done start.

A Chainlink node ships with a few built in core adapters and initiators. In order to make Chainlink easily extendable, it supports External Adapters and Remote Initiators. Find out more about [External Adapters here](https://docs.chain.link/docs/external-adapters).

### Communicating with the Remote Initiator

Communication with each Remote Initiators is handled by an Initiator Bridge. Initiator Bridges handle the authentication between to and from the Remote Initiator and where to send the messages. When creating a Bridge two parameters are required: a Name and a URL. The Name is used in subsequent Job Specifications as an easy way to identify the Initiator that is triggering new Runs. The URL specifies where to send messages to the Remote Initiator.

When the Bridge is created it generates two sets of credentials: Outgoing and Incoming. The Outgoing Access Key and Secret are used to authenticate messages sent from the Core to the Remote Initiator. The Incoming Access Key and Secret are used to authenticate messages sent from the Remote Initiator to the Core.

### Protocol

#### Setup

1. Neil, the node operator, spins up an Remote Initiator, and creates an Initiator Bridge pointing to the Remote Initiator. Neil then configures the Remote Initiator with the credentials to secure communication to and from the Remote Initiator.

#### Job Creation

2. Neil creates a Job, whose Job Specification uses the Remote Initiator, on the Core.
3. The Core sends the External Initiator parameters from the Job Spec to the External Initiator and the Job ID, via the Initiator Bridge with Outgoing Credentials.
4. The External Initiator does whatever setup it needs to listen for events, e.g. subscribing to notifications or begin polling an external service.

#### Triggering a Run

5. Whatever service/logic the Remote Initiator uses to decide whether to run notifies the Initiator that the conditions have been met.
6. The Remote Initiator notifies the Core that it should run the Job. It sends the Job ID along with any Run Request Parameters for initiating the Run, and authenticates with Incoming Credentials.
7. The Core creates a new Run of the Job initiated with whatever Run Request Parameters, kicking off a new Run and triggering any necessary side effects.