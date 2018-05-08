This guide is meant to give developers on Windows a starting point for Chainlink development. 

#### Install [Chocolatey](https://chocolatey.org/install)

Chocolatey allows for simple package management on Windows (similar to apt and yum for Linux). In an elevated PowerShell prompt, run:

```powershell
C:\> choco install -y mingw make git python2 curl nodejs golang yarn
```

_After this point, Windows commands should be ran from a normal (non-administrative) PowerShell prompt._

#### Install and Configure [Docker](https://docs.docker.com/install/#desktop)

_Setting up Docker on Windows is out of scope for this guide. Docker requires Windows 10 Pro or Enterprise to install._

_Alternatively, you can run [Parity](https://www.parity.io/) directly in an elevated PowerShell prompt, but you will need to invoke it as `parity.exe --config miner.toml`, and you will need the required [DevNet](https://github.com/smartcontractkit/devnet) files._

#### Setup Paths

```powershell
C:\> mkdir $env:USERPROFILE\go\bin
C:\> [Environment]::SetEnvironmentVariable("GOPATH", "$env:USERPROFILE\go", "User")
C:\> [Environment]::SetEnvironmentVariable("PATH", "C:\tools\mingw64\bin;$env:ProgramFiles\Docker\Docker\Resources\bin;$env:USERPROFILE\go\bin;$env:APPDATA\npm;$env:Path", "User")
```

Close and re-open Powershell.

#### Install Truffle

```powershell
C:\> npm install -g truffle
```

#### Install Dep

```powershell
C:\> go get -u github.com/golang/dep/cmd/dep
```

#### Download Chainlink and enter the directory

```powershell
C:\> go get -d github.com/smartcontractkit/chainlink
C:\> cd $env:GOPATH\src\github.com\smartcontractkit\chainlink
```

#### Install

```powershell
C:\> dep ensure
C:\> go install
```

_At this point, you can [import a keystore file](https://github.com/smartcontractkit/chainlink/wiki/Importing-Keys) if you need._

#### Run the DevNet image (in a new window)

```powershell
C:\> docker run -p 18545:8545 -p 18546:8546 smartcontract/devnet:latest
```

#### Deploy the contracts

```powershell
C:\> cd solidity
C:\> yarn install
C:\> truffle migrate --network devnet
```

#### (Optional) Connect to the local Devnet blockchain

```powershell
C:\> truffle console --network devnet
```

You can use the Truffle Console to interact with the deployed contracts:

```shell
truffle(devnet)> GetterSetter.deployed().then(con => con.getUint256())
truffle(devnet)> GetterSetter.deployed().then(con => con.setUint256(45))
truffle(devnet)> GetterSetter.deployed().then(con => con.getUint256())
```

#### Save environment variables

Go to System > Advanced system settings > Environment Variables

Add the following variables under System Variables

| Variable name | Variable value |
| --- | --- |
| LOG_LEVEL | debug |
| ROOT | $env:GOPATH\src\github.com\smartcontractkit\chainlink\internal\devnet |
| ETH_URL | ws://localhost:18546 |
| ETH_CHAIN_ID | 17 |
| TX_MIN_CONFIRMATIONS | 2 |
| USERNAME | chainlink |
| PASSWORD | twochains |

#### Start the Chainlink node for development (in a new window)

```powershell
C:\> chainlink node -d -p "T.tLHkcmwePT/p,]sYuntjwHKAsrhm#4eRs4LuKHwvHejWYAC2JP4M8HimwgmbaZ"
```

You can now add JobSpecs (after setting the $USERNAME and $PASSWORD variables in the other window)

```powershell
C:\> chainlink c internal/fixtures/web/hello_world_job.json
```

View JobSpecs

```powershell
C:\> chainlink s $JOBID
```

Start JobRuns

```powershell
C:\> chainlink r $JOBID
```