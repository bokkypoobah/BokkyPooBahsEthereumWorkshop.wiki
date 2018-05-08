Notes to go with [#53 \[Intermediate\] Raw JavaScript Smart Contracts Testing & Continuation of #50](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/250505904/).

<br />

<hr />

## Table Of Contents

* [References](#references)
* [Shell Script](#shell-script)
* [JavaScript](#javascript)

<br />

<hr />

## References

* http://remix.ethereum.org
* https://tiswww.case.edu/php/chet/bash/bashref.html
* [Workshop #31 \[Introduction\] Blockchains & Crypto Safety, And Smart Contracts #1](Workshop-%2331-%5BIntroduction%5D-Blockchains-&-Crypto-Safety,-And-Smart-Contracts-%231)
* https://ethereum.stackexchange.com/
* https://consensys.github.io/smart-contract-best-practices/
* https://github.com/ethereum/wiki/wiki/JavaScript-API
* https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/

<br />

<hr />

## Shell Script

Run Go-Ethereum (`geth`) in `--dev` mode


Create a file in your test subdirectory named e.g. `00_runGeth.sh` with the following contents:

```
#!/bin/sh

rm -f ./testchain/geth/chaindata/*

geth --dev --dev.period 1 --datadir ./testchain console
```

Save the file, then run the following command to turn on the executable bit:

```
chmod 700 00_runGeth.sh
```

To execute your command:

```
./00_runGeth.sh
```

Create the file `01_runTest1.sh` with the following content:

```
#!/bin/sh

geth --datadir ./testchain attach
```

Save the file, then run the following command to turn on the executable bit:

```
chmod 700 01_runTest1.sh
```

Copy the first `01_runTest1.sh` into a new `02_attach.sh` so we can use this to attach to the
`geth` node. We will be editing `01_runTest1.sh` to build our testing.

We now modify our `01_runTest1.sh` testing script to extract only the data we want to see:

```
#!/bin/sh

geth --datadir ./testchain attach << EOF | grep "RESULT: " | sed "s/RESULT: //"
// geth --datadir ./testchain attach << EOF

eth.accounts;

console.log("RESULT: eth.accounts[0]: " + eth.accountsx[0]);

console.log("RESULT: balance: " + web3.fromWei(eth.getBalance(eth.accounts[0]), "ether") + " ETH");

console.log("RESULT: hello");

EOF
```


<br />

<hr />

## JavaScript

<br />

<hr />

