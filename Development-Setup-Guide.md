# The Complete Setup Guide for a Chainlink Development Environment

#### Install Go, Git, developer tools, Python (2.7), curl

Debian-based Linux (Ubuntu, Mint, etc.)

```bash
$ sudo apt install -y git build-essential python curl golang-go
```

Red Hat-based Linux (CentOS, Fedora, etc.)

```bash
$ sudo yum groupinstall -y 'C Development Tools and Libraries' 
$ sudo yum install -y git python curl golang-go
```

Mac OSX

```bash
$ brew install git curl golang
```

Windows-based environments can follow the instructions [here](https://github.com/smartcontractkit/chainlink/wiki/Windows-Development-Setup).

_After this point, instructions should be general for any *nix flavored operating system._

#### Install [NVM](https://github.com/creationix/nvm#install-script)

#### Install Node.JS via `nvm`

```bash
$ nvm install --lts
```

#### Install Yarn & Truffle with `npm`

```bash
$ npm install -g truffle
$ npm install -g yarn
```

#### Install [Docker for Mac](https://www.docker.com/docker-mac) or [Docker CE](https://docs.docker.com/install/#server) (follow instructions on site)

##### Linux: Add your `$USER` to the `docker` group

```bash
$ sudo gpasswd -a $USER docker
$ su $USER # Or log out and log back in
```

#### Ensure you have the latest [Go](https://golang.org/dl/)

##### Setup paths

```bash
$ mkdir ~/go
$ export GOPATH=~/go
$ export PATH=$PATH:/usr/local/go/bin:~/go/bin
```

##### Optionally save these paths to your profile

```bash
$ echo "GOPATH=$GOPATH" >> ~/.bashrc
$ echo "PATH=$PATH" >> ~/.bashrc
```

#### Install Dep

```bash
$ go get -u github.com/golang/dep/cmd/dep
```

#### Download Chainlink and enter the directory

```bash
$ go get -d github.com/smartcontractkit/chainlink
$ cd $GOPATH/src/github.com/smartcontractkit/chainlink
```

#### Install

```bash
$ make install
```

_At this point, you can [import a keystore file](https://github.com/smartcontractkit/chainlink/wiki/Importing-Keys) if you need._

#### Run the DevNet image (in a new window)

```bash
$ ./internal/bin/devnet
```

#### Deploy the contracts

```bash
$ yarn install
$ cd solidity
$ truffle migrate --network development
```

#### (_Optional_) Connect to the local Devnet blockchain

```bash
$ truffle console --network development
```

You can use the Truffle Console to interact with the deployed contracts:

```bash
truffle(Development)> GetterSetter.deployed().then(con => con.getUint256())
truffle(Development)> GetterSetter.deployed().then(con => con.setUint256(45))
truffle(Development)> GetterSetter.deployed().then(con => con.getUint256())
```

#### Start the Chainlink node for development (in a new window)

```bash
$ ./internal/bin/cldev
```

When interacting with the running node, you will need to have your `USERNAME` and `PASSWORD` environment variables set. We use [direnv](https://github.com/direnv/direnv/) to automatically set these per-directory.

You can manually set them by running

```bash
$ export USERNAME=chainlink
$ export PASSWORD=twochains
```

You can now add JobSpecs

```bash
$ chainlink c internal/fixtures/web/hello_world_job.json
```

View JobSpecs

```bash
$ chainlink s $JOBID
```

Start JobRuns

```bash
$ chainlink r $JOBID
```