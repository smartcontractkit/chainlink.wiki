# The Complete Setup Guide for a Chainlink Development Environment

#### Install Go, Git, developer tools, Python (2.7), curl

Debian-based Linux (Ubuntu, Mint, etc.)

```bash
sudo apt install -y git build-essential python curl golang-go
```

Red Hat-based Linux (CentOS, Fedora, etc.)

```bash
sudo yum groupinstall -y 'C Development Tools and Libraries' 
sudo yum install -y git python curl golang-go
```

Mac OSX

```bash
brew install git curl golang
```

Windows-based environments can follow the instructions [here](https://github.com/smartcontractkit/chainlink/wiki/Windows-Development-Setup).

_After this point, instructions should be general for any *nix flavored operating system._

#### Install [Node.JS](https://nodejs.org/en/download/package-manager/)

#### Install Yarn & Truffle with `npm`

```bash
sudo npm install -g truffle
sudo npm install -g yarn
```

#### Install [Docker for Mac](https://www.docker.com/docker-mac) or [Docker CE](https://docs.docker.com/install/#server) (follow instructions on site)

##### Linux: Add your `$USER` to the `docker` group

```bash
sudo gpasswd -a $USER docker
su $USER # Or log out and log back in
```

#### Ensure you have the latest [Go](https://golang.org/dl/)

##### Setup paths

```bash
mkdir ~/go
export GOPATH=~/go
export PATH=$PATH:/usr/local/go/bin:~/go/bin
```

##### Optionally save these paths to your profile

```bash
echo "GOPATH=$GOPATH" >> ~/.bashrc
echo "PATH=$PATH" >> ~/.bashrc
source ~/.bashrc
```

#### Install Dep

```bash
go get -u github.com/golang/dep/cmd/dep
```

#### Download Chainlink and install dependencies

```bash
go get -d github.com/smartcontractkit/chainlink
cd $GOPATH/src/github.com/smartcontractkit/chainlink
make dep
```

#### Run the DevNet image (in a new window)

```bash
cd $GOPATH/src/github.com/smartcontractkit/chainlink
./internal/bin/devnet
```

#### Create a self-signed certificate and key

```bash
cd $GOPATH/src/github.com/smartcontractkit/chainlink
./internal/bin/self-signed-certs
```

#### Start the Chainlink node for development (in a new window)

```bash
cd $GOPATH/src/github.com/smartcontractkit/chainlink
./internal/bin/cldev
```

Now you can navigate to the [interacting with the Chainlink node](https://github.com/smartcontractkit/chainlink/wiki/Interacting-With-the-Chainlink-Node) page.

#### Deploy the contracts

```bash
cd $GOPATH/src/github.com/smartcontractkit/chainlink
yarn install
cd solidity
truffle migrate --network development
```

#### (_Optional_) Connect to the local Devnet blockchain

```bash
truffle console --network development
```

You can use the Truffle Console to interact with the deployed contracts:

```bash
GetterSetter.deployed().then(con => con.getUint256())
GetterSetter.deployed().then(con => con.setUint256(45))
GetterSetter.deployed().then(con => con.getUint256())
```