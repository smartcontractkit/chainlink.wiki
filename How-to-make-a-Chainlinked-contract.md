# WIP - Creating Chainlinked Contracts

## Requesting contract

### Imports

In order to make your contract `Chainlinked`, you'll want to import the Chainlinked.sol contract:

```
import "chainlink/solidity/contracts/Chainlinked.sol";
```

You can get the `Chainlinked.sol` contract [here](https://github.com/smartcontractkit/chainlink/tree/master/solidity/contracts).

Then you can add the inheritance to your contract:

```
MyContract is Chainlinked {
...
```

### Usage

Here is an example of a Chainlink request, called a `run`:

```
  function requestEthereumPrice(string _currency)
    public
    onlyOwner
  {
    ChainlinkLib.Run memory run = newRun(jobId, this, "fulfill(bytes32,uint256)");
    run.add("url", "https://min-api.cryptocompare.com/data/price?fsym=ETH&tsyms=USD,EUR,JPY");
    string[] memory path = new string[](1);
    path[0] = _currency;
    run.addStringArray("path", path);
    requestId = chainlinkRequest(run, LINK(1));
  }
```

Additionally, you may want the functionality to cancel a request:

```
  function cancelRequest(uint256 _internalId) 
    public 
    onlyOwner
  {
    oracle.cancel(_internalId);
  }
```

## Consuming contract

```
  function fulfill(bytes32 _requestId, uint256 _price)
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