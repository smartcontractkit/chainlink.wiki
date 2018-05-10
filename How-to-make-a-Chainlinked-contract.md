# Creating Chainlinked Contracts

Making your contract "Chainlinked" allows the contract to request data from the Chainlink network. Feel free to ask us on [Gitter](https://gitter.im/smartcontractkit-chainlink/Lobby) if you have any questions!

### Adding Chainlink to your project

In your `package.json` add the following line under `"dependencies"`:

```
"chainlink": "github:smartcontractkit/chainlink"
```

You can then install the Chainlink contracts by running `npm install`.

### Importing Chainlinked

In order to make your contract `Chainlinked`, you'll want to import the Chainlinked.sol contract:

```
import "chainlink/solidity/contracts/Chainlinked.sol";
```

Then you can add inheritance to your contract:

```
MyContract is Chainlinked, Ownable {
...
```

### Requesting data

Here is an example of a Chainlink request, called a `run`:

```
  function requestEthereumPrice(string _currency) public onlyOwner {
    ChainlinkLib.Run memory run = newRun(jobId, this, "fulfill(bytes32,uint256)");
    run.add("url", "https://min-api.cryptocompare.com/data/price?fsym=ETH&tsyms=USD,EUR,JPY");
    string[] memory path = new string[](1);
    path[0] = _currency;
    run.addStringArray("path", path);
    requestId = chainlinkRequest(run, LINK(1));
  }
```

You give the JobID in the constructor of your contract or you can supply it as a parameter for your requesting function.

```
function requestEthereumPrice(string _currency, bytes32 jobId) public onlyOwner {
  ChainlinkLib.Run memory run = newRun(jobId, this, "fulfill(bytes32,bytes32)");
  ...
```

Additionally, you may want the functionality to cancel a request, this is implemented through the deployed oracle contract:

```
  function cancelRequest(uint256 _requestId) public onlyOwner {
    oracle.cancel(_requestId);
  }
```

### Receiving data

In the example above, `fulfill` is the callback method supplied in `requestEthereumPrice`. 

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

You can view additional examples of how to create Chainlinked contracts [here](https://github.com/smartcontractkit/chainlink/tree/master/examples/ropsten).

### Deploying to Ropsten

In order for a contract to make use of the Ropsten network, you'll need to have the address of the deployed Ropsten LINK token, and our oracle contract. The Ropsten LINK token's address is `"0x20fE562d797A42Dcb3399062AE9546cd06f63280"` and the oracle contract's address is `"0x5be84B6381d45579Ed04A887B8473F76699E0389"`.

You will also need the `JobID` as bytes when invoking a new run. We have pre-made jobs available for you. Types with "x100" indicate that the value received from the given endpoint will be multiplied by 100 before being written to the blockchain.

| Type | String | Bytes |
| --- | --- | --- |
| Uint256 | 5eadba6f077e4ca8ac88cc370eb66a5f | 0x3565616462613666303737653463613861633838636333373065623636613566 |
| Uint256x100 | d41a0bdf968a43aca8822cf81a2c1fa7 | 0x6434316130626466393638613433616361383832326366383161326331666137 |
| Bytes32 | 2660763707434f35bb58a9db33ee1803 | 0x3236363037363337303734333466333562623538613964623333656531383033 |
| Int256 | cdda8f68cb3e4108a83977c9c600d3a7 | 0x6364646138663638636233653431303861383339373763396336303064336137 |
| Int256x100 | 9a888d17f766458d99dfea62588c8280 | 0x3961383838643137663736363435386439396466656136323538386338323830 |

An example of what the JobSpec of the `Bytes32` job looks like:

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0x5be84B6381d45579Ed04A887B8473F76699E0389"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "ethbytes32" },
        { "type": "ethtx" }
    ]
}
```
