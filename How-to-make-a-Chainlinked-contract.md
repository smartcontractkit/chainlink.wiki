# Creating Chainlinked Contracts

Making your contract "Chainlinked" allows the contract to request data from the Chainlink network. Feel free to ask us on [Gitter](https://gitter.im/smartcontractkit-chainlink/Lobby) if you have any questions!

### Adding Chainlink to your project

The required contracts can be added to your project by using the following command:

```
$ yarn add github:smartcontractkit/chainlink
```

### Importing Chainlinked

Once you've imported the `Chainlinked.sol` contract, your contract can inherit the `Chainlinked` behavior:

```
import "chainlink/solidity/contracts/Chainlinked.sol";

contract MyContract is Chainlinked {
...
```

### Requesting data

Here is an example of a Chainlink request, called a `run`:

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

You give the JobID in the constructor of your contract or you can supply it as a parameter for your requesting function.

```
function requestEthereumPrice(string _currency, bytes32 jobId) public onlyOwner {
  ChainlinkLib.Run memory run = newRun(jobId, this, "requestedDataCallback(bytes32,uint256)");
  ...
```

### Cancelling an unfilfilled request

You may want the functionality to cancel a request, this is implemented through the deployed oracle contract:

```
  function cancelRequest(uint256 _requestId) 
    public
    ifAgreed(_requestId)
  {
    oracle.cancel(_requestId);
    ...
```

### Receiving data

In the example above, `requestedDataCallback` is the callback method supplied in `requestEthereumPrice`. 

```
  function requestedDataCallback(bytes32 _requestId, uint256 _price)
    public
    onlyOracle
    checkRequestId(_requestId)
  {
    emit RequestFulfilled(_requestId, _price);
    currentPrice = _price;
  }

  modifier checkRequestId(bytes32 _requestId) {
    require(requestId == _requestId);
    _;
  }
```

You can view additional examples of how to create Chainlinked contracts [here](https://github.com/smartcontractkit/chainlink/tree/master/examples/ropsten).

### Deploying to Ropsten

In order for a contract to make use of the Ropsten network, you'll need to have the address of the deployed Ropsten LINK token, and our oracle contract. The Ropsten LINK token's address is `"0x20fE562d797A42Dcb3399062AE9546cd06f63280"` and the oracle contract's address is `"0xA39A4cC64C91267EC1376f6861aAC0622352de8F"`.

You will also need the `JobID` as bytes when invoking a new run. We have pre-made jobs available for you. Types with a Multiplier indicate that the value received from the given endpoint will be multiplied by the specified "times" value before being written to the blockchain. The string value of the JobIDs will need to be given to the Run as bytes.

| Type | Job ID | Required Params |
| --- | --- | --- |
| [Bytes32](https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethbytes32) | 0de7b99e32564e1cadf77ec5914f1734 | `url`(string),<br/>`path`(array of strings) |
| [Int256](https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethint256) | 45f24e7f6da44657aaac1b92ab86cc82 | `url`(string),<br/>`path`(array of strings) |
| [Int256 Multiplier](https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethint256-multiplier) | aa07b77beabf42e596bd0f45a10aa1c7 | `url`(string),<br/>`path`(array of strings), <br/>`times`(int) |
| [Uint256](https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethuint256) | e584d6df5f7046b388009e47a0752ba6 | `url`(string),<br/>`path`(array of strings) |
| [Uint256 Multiplier](https://github.com/smartcontractkit/chainlink/wiki/JobSpecs#ethuint256-multiplier) | d4a0d580aba44bc09e43a7601025d793 | `url`(string),<br/>`path`(array of strings), <br/>`times`(int) |

