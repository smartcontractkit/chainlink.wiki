## Penalty Deposits

From the [white paper](https://link.smartcontract.com/whitepaper):

> _Amount of penalty payments_: If penalty payments were locked in to assure a node operator’s performance, the result would be a financial metric of an oracle provider’s commitment not to engage in an “exit scam” attack, where the provider takes users’ money and doesn’t provide services. This metric would involve both a temporal and a financial dimension.

Basic functions:
- **Deposit**: The node deposits an amount of LINK to the oracle contract
- **Lock**: When a request which requires a penalty fee is accepted, that amount is locked
- **Unlock**: When the node fulfills the request that required a penalty fee, that amount is unlocked
- **Withdraw**: The node withdraws any unlocked amount of LINK from the oracle contract

### Depositing

Depositing LINK requires a small amount of gas to pay for the transaction. Your Ethereum address on the node will need to be funded for the deposit transaction to succeed.
<!--
#### GUI

- From the menu, navigate to the {?} page.
- In the Deposit section, enter the amount of LINK you would like to deposit in the input field.
- Click the Deposit button

#### CLI

- Use the `chainlink deposit` command
- Example: `chainlink deposit 10`
  - Deposits 10 LINK from your node's address to the oracle contract.

#### API

- POST to the endpoint `/v2/deposit` with data formatted as JSON
- Example: `curl -X POST -H 'Content-Type: application/json' -d '{"amount":10}' http://localhost:6688/v2/deposit`
-->
### Withdrawing

You may withdraw your LINK which is not currently locked in a request as a penalty fee at any time. Once again, your Ethereum address on the node will pay for the transaction fee.
<!--
#### GUI

- From the menu, navigate to the {?} page.
- In the Withdraw section, enter the amount of LINK you would like to withdraw in the input field.
- Click the Withdraw button

#### CLI

- Use the `chainlink withdraw <amount> <to>` command
- Example (replace `0xcafe000` with the address to withdraw to):
  `chainlink withdraw 10 0xcafe000`
  - Withdraws 10 LINK from the oracle contract to the address specified.

#### API

- POST to the endpoint `/v2/withdraw` with data formatted as JSON
- Example:
  `curl -X POST -H 'Content-Type: application/json' -d '{"amount":10,"address":"0xcafe000"}' http://localhost:6688/v2/withdraw`
-->
### Example Scenarios

Additional actions used in the scenarios:
- **Require**: The requester may _require_ a specified amount of LINK be locked as a penalty fee for a request
- **Fulfills**: The node _fulfills_ a request by returning an acceptable to the oracle contract

#### Scenario A: Node meets deposit requirement
1. NodeA deposits 100 LINK to the Oracle contract
  <br/>`NodeA -(Deposit 100 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 0 Penalty, 100 Withdrawable_
2. Request created that requires each node to lock 10 LINK as a penalty fee
  <br/>`Requester -(Require 10 LINK)> OracleContract`
3. NodeA accepts
  <br/>`NodeA -(Lock 10 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 10 Penalty, 90 Withdrawable_
4. NodeA fulfills the request
  <br/>`NodeA -(Fulfills)> OracleContract -(Unlock 10 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 0 Penalty, 100 Withdrawable_

#### Scenario B: Node does not deposit
1. NodeA never deposits LINK to the Oracle contract
2. Request created that requires each node to lock 10 LINK as a penalty fee
  <br/>`Requester -(Require 10 LINK)> OracleContract`
3. NodeA is unable to accept

#### Scenario C: Node cannot meet deposit requirement part 1
1. NodeA deposits 100 LINK to the Oracle contract
  <br/>`NodeA -(Deposit 100 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 0 Penalty, 100 Withdrawable_
2. Request created that requires each node to lock 110 LINK as a penalty fee
  <br/>`Requester -(Require 110 LINK)> OracleContract`
3. NodeA is unable to accept

#### Scenario D: Node cannot meet deposit requirement part 2
1. NodeA deposits 100 LINK to the Oracle contract
  <br/>`NodeA -(Deposit 100 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 0 Penalty, 100 Withdrawable_
2. RequestA created that requires each node to lock 100 LINK as a penalty fee
  <br/>`RequesterA -(Require 100 LINK)> OracleContract`
3. NodeA accepts
  <br/>`NodeA -(Lock 100 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 100 Penalty, 0 Withdrawable_
4. RequestB created that requires each node to lock 10 LINK as a penalty fee
  <br/>`RequesterB -(Require 10 LINK)> OracleContract`
5. NodeA is unable to accept RequestB
6. NodeA fulfills RequestA
  <br/>`NodeA -(Fulfills)> OracleContract -(Unlock 100 LINK)> OracleContract`
  <br/>_Balances: 100 Total, 0 Penalty, 100 Withdrawable_
