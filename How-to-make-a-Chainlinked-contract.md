# Creating Chainlinked Contracts

Developers wanting to add external data to their contracts will need to import the <a href="https://github.com/smartcontractkit/chainlink/blob/master/solidity/contracts/Chainlinked.sol" target="_blank">Chainlinked</a> contract into their project. The Chainlinked contract contains helper methods in order to simplify the process of making a Chainlink request on-chain for external data.

If you have any questions, feel free to ask us on <a href="https://gitter.im/smartcontractkit-chainlink/Lobby" target="_blank">Gitter</a>!

### Adding Chainlink to your project

Start off by adding Chainlink to your project, which is <a href="https://github.com/smartcontractkit/chainlink" target="_blank">hosted on GitHub</a>.

```bash
$ yarn add github:smartcontractkit/chainlink
```

### Connect your smart contract to the Chainlink Network

Import `Chainlinked.sol` into your contract so you can inherit the `Chainlinked` behavior.
```
import "chainlink/solidity/contracts/Chainlinked.sol";

contract MyContract is Chainlinked {
  constructor()
    public
  {
    setLinkToken(0x20fE562d797A42Dcb3399062AE9546cd06f63280);
    setOracle(0xA39A4cC64C91267EC1376f6861aAC0622352de8F);
    ...
```

Or if using <a href="https://remix.ethereum.org/" target="_blank">Remix</a>, simply use the Github URL as your import path.
```
import "github.com/smartcontractkit/chainlink/solidity/contracts/Chainlinked.sol";

contract MyContract is Chainlinked {
  constructor()
    public
  {
    setLinkToken(0x20fE562d797A42Dcb3399062AE9546cd06f63280);
    setOracle(0xA39A4cC64C91267EC1376f6861aAC0622352de8F);
    ...
```

### Requesting data

Here is an example of a Chainlink request from Solidity, called a `run`:

```
  function requestEthereumPrice(string _currency) public onlyOwner {
    ChainlinkLib.Run memory run = newRun(jobId, this, "requestedDataCallback(bytes32,uint256)");
    run.add("url", "https://min-api.cryptocompare.com/data/price?fsym=ETH&tsyms=USD,EUR,JPY");
    string[] memory path = new string[](1);
    path[0] = _currency;
    run.addStringArray("path", path);
    run.addInt("times", 100);
    requestId = chainlinkRequest(run, LINK(1));
  }
```

For details on which parameters to specify, see our <a href="https://github.com/smartcontractkit/chainlink/wiki/Adapters" target="_blank">adapters</a> page.

### Receiving data

In the example above `requestedDataCallback` is the callback method specified in the `requestEthereumPrice` method.

Be sure to add the `checkChainlinkFulfillment` modifier to ensure that only Chainlink can call this method. This modifier is included with the Chainlinked contract.
```
  function requestedDataCallback(bytes32 _requestId, uint256 _reportedPrice)
    public checkChainlinkFulfillment(_requestId)
  {
    calculatePayout(_reportedPrice); // run your calculation with the reported data
    ...
```

### Deploying to the blockchain

In order for a contract to make use of the Chainlink network, you'll need to have the address of the LINK token contract and our oracle contract. 

You will also need the `JobID` as bytes when invoking a new run. We have pre-made jobs available for you. Types with a Multiplier indicate that the value received from the given endpoint will be multiplied by the specified "times" value before being written to the blockchain. The string value of the JobIDs will need to be given to the Run as bytes.

#### Ropsten

LINK token address: <a href="https://ropsten.etherscan.io/address/0x20fE562d797A42Dcb3399062AE9546cd06f63280" target="_blank">"0x20fE562d797A42Dcb3399062AE9546cd06f63280"</a>

Oracle address: <a href="https://ropsten.etherscan.io/address/0xA39A4cC64C91267EC1376f6861aAC0622352de8F" target="_blank">"0xA39A4cC64C91267EC1376f6861aAC0622352de8F"</a>

#### Rinkeby

LINK token address: <a href="https://rinkeby.etherscan.io/address/0x01BE23585060835E02B77ef475b0Cc51aA1e0709" target="_blank">"0x01BE23585060835E02B77ef475b0Cc51aA1e0709"</a>

Oracle address: <a href="https://rinkeby.etherscan.io/address/0x32f5009789310dF4F971bf211E15a723269709C3" target="_blank">"0x32f5009789310dF4F971bf211E15a723269709C3"</a>

### Job Specs

| Type | Job ID | Required Params |
| --- | --- | --- |
| <a href="https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethbytes32" target="_blank">Bytes32</a> | Ropsten: 0de7b99e32564e1cadf77ec5914f1734<br/>Rinkeby: 7f075add62e5455bb527025930ceb4f5 | `url`(string),<br/>`path`(array of strings) |
| <a href="https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethint256" target="_blank">Int256</a> | Ropsten: 45f24e7f6da44657aaac1b92ab86cc82<br/>Rinkeby: c8086213e8b9402c995fe37ee0f73043 | `url`(string),<br/>`path`(array of strings) |
| <a href="https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethint256-multiplier" target="_blank">Int256 Multiplier</a> | Ropsten: aa07b77beabf42e596bd0f45a10aa1c7<br/>Rinkeby: 80f21e24cdfb4e64be00a5408e316043 | `url`(string),<br/>`path`(array of strings), <br/>`times`(int) |
| <a href="https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethuint256" target="_blank">Uint256</a> | Ropsten: e584d6df5f7046b388009e47a0752ba6<br/>Rinkeby: cbbbd1d623c249299773198d6629b81a | `url`(string),<br/>`path`(array of strings) |
| <a href="https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethuint256-multiplier" target="_blank">Uint256 Multiplier</a> | Ropsten: d4a0d580aba44bc09e43a7601025d793<br/>Rinkeby: c3ac52b391df47ecab7bf9d4e37d8055 | `url`(string),<br/>`path`(array of strings), <br/>`times`(int) |

