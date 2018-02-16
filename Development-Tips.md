## Direnv

We use [direnv](https://github.com/direnv/direnv/) to set up PATH and aliases 
for a friendlier developer experience. Here is an example `.envrc` that we use:

```bash
$ cat .envrc
export ROOT=tmp/.chainlink
PATH_add tmp
PATH_add solidity/node_modules/.bin
PATH_add devnet
```

Direnv can be installed by running

```bash
$ go get -u github.com/direnv/direnv
```

Environment variables that can be set in .envrc, along with default values that get used if no corresponding enviornment variable is found:

    LOG_LEVEL                Default: info
    ROOT                     Default: ~/.chainlink
    PORT                     Default: 6688
    USERNAME                 Default: chainlink
    PASSWORD                 Default: twochains
    ETH_URL                  Default: ws://localhost:8546
    ETH_CHAIN_ID             Default: 0
    CLIENT_NODE_URL          Default: http://localhost:6688
    ETH_MIN_CONFIRMATIONS    Default: 12
    ETH_GAS_BUMP_THRESHOLD   Default: 12
    ETH_GAS_BUMP_WEI         Default: 5000000000  (5 gwei)
    ETH_GAS_PRICE_DEFAULT    Default: 20000000000 (20 gwei)

## Colorized Test Output
Use grc to [colorize your test output](https://stackoverflow.com/a/40160711/2615087) and make it more readable.