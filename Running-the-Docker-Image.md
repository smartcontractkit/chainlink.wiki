# Running the Docker Image

- If using the local Devnet, follow [these](https://github.com/smartcontractkit/chainlink/wiki/Development-Tips#local-development-quickstart) instructions to start that image.
- If connecting to an Ethereum client, make sure that is running first with websockets enabled.
  - [Example for running Geth](https://github.com/smartcontractkit/chainlink/wiki/Development-Tips#geth)
  - [Example for running Parity](https://github.com/smartcontractkit/chainlink/wiki/Development-Tips#parity)

Download the latest version:
```bash
docker pull smartcontract/chainlink:latest
```

Create a persistent volume:
```bash
docker volume create --name chainlink
```

Create an environment file and populate with your variables, for example:
```bash
touch /home/$USER/.env
```
And populate it with values. You will need to change the [ETH_CHAIN_ID](https://ethereum.stackexchange.com/a/17101) to the network you're connecting to and the ETH_URL to the address of the machine running your Ethereum node.
```
ROOT=/chainlink
LOG_LEVEL=debug
ETH_URL=ws://172.17.0.1:18546
CLIENT_NODE_URL=http://localhost:6688
ETH_CHAIN_ID=3
TX_MIN_CONFIRMATIONS=2
TASK_MIN_CONFIRMATIONS=0
LINK_CONTRACT_ADDRESS=0x20fe562d797a42dcb3399062ae9546cd06f63280
```

Now you can run the Docker image:
```bash
docker run -p 6688:6688 \
           -p 6689:6689 \
           -v chainlink:/chainlink \
           -it --env-file=/home/$USER/.env \
           smartcontract/chainlink n
```

In a new window, you can interact with the Docker instance by using the command-line [API](https://github.com/smartcontractkit/chainlink/wiki/REST-API). For example:
```bash
docker run -it --env-file=/home/$USER/.env smartcontract/chainlink j
```