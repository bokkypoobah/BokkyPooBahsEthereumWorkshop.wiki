Notes to go with [#53 \[Intermediate\] Raw JavaScript Smart Contracts Testing & Continuation of #50](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/250505904/).

<br />

<hr />

## Table Of Contents

* [References](#references)
* [Prerequisites](#prerequisites)
* [Directories And Files](#directories-and-files)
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

## Prerequisites

* Operating system: Linux, OS/X or [Linux on Windows](https://docs.microsoft.com/en-us/windows/wsl/about)
* Blockchain client: Go-Ethereum (`geth`) from [releases](https://github.com/ethereum/go-ethereum/releases) and [installation instructions](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum)
* Solidity compiler: Solidity from [releases](https://github.com/ethereum/solidity/releases) and [installation instructions](http://solidity.readthedocs.io/en/v0.4.23/installing-solidity.html#binary-packages)

<br />

<hr />

## Directories And Files

At the end of this workshop, your directory structure and files should resemble the following list, where `~/Projects` can be substituted for your workspace:

```
~/Projects/Workshop53
  ~/Projects/Workshop53/contracts
    Workshop.sol
  ~/Projects/Workshop53/test
    00_runGeth.sh
    01_runTest1.sh
    02_attach.sh
```

<br />

<hr />

## Shell Script

### Run `geth` in `--dev` mode

In `~/Projects/Workshop53/test`, run the following command, and type `exit` to return to your terminal command prompt. This will run `geth` in `--dev` mode with
a block time of 1 second, and the blockchain data will be stored in ``~/Projects/Workshop53/test/testchain` subdirectory.

```sh
geth --dev --dev.period 1 --datadir ./testchain console
```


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

Create the `Workshop.sol` in your contracts subdirectory:

```
pragma solidity ^0.4.23;

contract Workshop {

    string public var1;
    uint public var2;

    constructor () public {
        var1 = "hello";
        var2 = 123;
    }

    function setVar1(string _var1) public {
        var1 = _var1;
    }

    function setVar2(uint _var2) public {
        var2 = _var2;
    }
}
```

Add in commands to compile and extract the Application Binary Interface (ABI) and bytecode for your smart contract:

```
#!/bin/sh

CONTRACT=Workshop.sol

cp ../contracts/$CONTRACT .

echo "var workshopOutput=`solc --optimize --pretty-json --combined-json abi,bin,interface $CONTRACT`;" > Workshop.js

geth --datadir ./testchain attach << EOF | grep "RESULT: " | sed "s/RESULT: //"
// geth --datadir ./testchain attach << EOF

loadScript("Workshop.js");

console.log("RESULT: " + JSON.stringify(workshopOutput));

var workshopAbi = JSON.parse(workshopOutput.contracts["$CONTRACT:Workshop"].abi);
var workshopBin = "0x" + workshopOutput.contracts["$CONTRACT:Workshop"].bin;

console.log("RESULT: workshopAbi=" + JSON.stringify(workshopAbi));
console.log("RESULT: workshopBin=" + JSON.stringify(workshopBin));

eth.accounts;

console.log("RESULT: eth.accounts[0]: " + eth.accountsx[0]);

console.log("RESULT: balance: " + web3.fromWei(eth.getBalance(eth.accounts[0]), "ether") + " ETH");

console.log("RESULT: hello");

EOF
```

Add the following commands to execute the transaction to deploy the contract to the blockchain:

```
#!/bin/sh

CONTRACT=Workshop.sol

cp ../contracts/$CONTRACT .

echo "var workshopOutput=`solc --optimize --pretty-json --combined-json abi,bin,interface $CONTRACT`;" > Workshop.js

# geth --datadir ./testchain attach << EOF | grep "RESULT: " | sed "s/RESULT: //"
geth --datadir ./testchain attach << EOF

loadScript("Workshop.js");

console.log("RESULT: " + JSON.stringify(workshopOutput));

var workshopAbi = JSON.parse(workshopOutput.contracts["$CONTRACT:Workshop"].abi);
var workshopBin = "0x" + workshopOutput.contracts["$CONTRACT:Workshop"].bin;

console.log("RESULT: workshopAbi=" + JSON.stringify(workshopAbi));
console.log("RESULT: workshopBin=" + JSON.stringify(workshopBin));


// -----------------------------------------------------------------------------
var deployWorkshopMessage = "Deploy Workshop";
// -----------------------------------------------------------------------------
console.log("RESULT: --- " + deployWorkshopMessage + " ---");
var workshopContract = web3.eth.contract(workshopAbi);
// workshopContract;
console.log("RESULT: " + JSON.stringify(workshopContract));

var workshopTx = null;
var workshopAddress = null;
console.log("RESULT: DEBUG 1");
var workshop = workshopContract.new({from: eth.accounts[0], data: workshopBin, gas: 4000000},
  function(e, contract) {
    console.log("RESULT: DEBUG 2" + JSON.stringify(e));
    if (!e) {
      console.log("RESULT: DEBUG 2a");
      if (!contract.address) {
        workshopTx = contract.transactionHash;
        console.log("RESULT: DEBUG 3");
      } else {
        console.log("RESULT: DEBUG 4");
        workshopAddress = contract.address;
        console.log("RESULT: DEBUG 5");
        console.log("DATA: workshopAddress=" + workshopAddress);
        console.log("RESULT: DEBUG 6");
      }
    }
  }
);
console.log("RESULT: DEBUG 7");
while (txpool.status.pending > 0) {
}
console.log("RESULT: var1=" + workshop.var1());
console.log("RESULT: var2=" + workshop.var2());
console.log("RESULT: ");

// -----------------------------------------------------------------------------
var modifyVarssMessage = "Modifying Vars";
// -----------------------------------------------------------------------------
console.log("RESULT: --- " + modifyVarssMessage + " ---");
var modifyVars1Tx = workshop.setVar1("Hello, World!4567890123456789012345", {from: eth.accounts[0], gas: 100000});
var modifyVars2Tx = workshop.setVar2(456, {from: eth.accounts[0], gas: 100000});
while (txpool.status.pending > 0) {
}

console.log("RESULT: modifyVars1Tx=" + JSON.stringify(eth.getTransaction(modifyVars1Tx)));
console.log("RESULT: modifyVars1TxReceipt=" + JSON.stringify(eth.getTransactionReceipt(modifyVars1Tx)));
console.log("RESULT: modifyVars2Tx=" + JSON.stringify(eth.getTransaction(modifyVars2Tx)));
console.log("RESULT: modifyVars2TxReceipt=" + JSON.stringify(eth.getTransactionReceipt(modifyVars2Tx)));

console.log("RESULT: var1=" + workshop.var1());
console.log("RESULT: var2=" + workshop.var2());
console.log("RESULT: ");


console.log("RESULT: eth.accounts[0]: " + eth.accounts[0]);
console.log("RESULT: balance: " + web3.fromWei(eth.getBalance(eth.accounts[0]), "ether") + " ETH");
console.log("RESULT: hello");

EOF
```

Latest version:

```
#!/bin/sh

CONTRACT=Workshop.sol

cp ../contracts/$CONTRACT .

echo "var workshopOutput=`solc --optimize --pretty-json --combined-json abi,bin,interface $CONTRACT`;" > Workshop.js

geth --datadir ./testchain attach << EOF | grep "RESULT: " | sed "s/RESULT: //"
// geth --datadir ./testchain attach << EOF

loadScript("Workshop.js");

console.log("RESULT: " + JSON.stringify(workshopOutput));

var workshopAbi = JSON.parse(workshopOutput.contracts["$CONTRACT:Workshop"].abi);
var workshopBin = "0x" + workshopOutput.contracts["$CONTRACT:Workshop"].bin;

console.log("RESULT: workshopAbi=" + JSON.stringify(workshopAbi));
console.log("RESULT: workshopBin=" + JSON.stringify(workshopBin));


// -----------------------------------------------------------------------------
var deployWorkshopMessage = "Deploy Workshop";
// -----------------------------------------------------------------------------
console.log("RESULT: --- " + deployWorkshopMessage + " ---");
var workshopContract = web3.eth.contract(workshopAbi);
// workshopContract;
console.log("RESULT: " + JSON.stringify(workshopContract));

var workshopTx = null;
var workshopAddress = null;
console.log("RESULT: DEBUG 1");
var workshop = workshopContract.new({from: eth.accounts[0], data: workshopBin, gas: 4000000},
  function(e, contract) {
    console.log("RESULT: DEBUG 2" + JSON.stringify(e));
    if (!e) {
      console.log("RESULT: DEBUG 2a");
      if (!contract.address) {
        workshopTx = contract.transactionHash;
        console.log("RESULT: DEBUG 3");
      } else {
        console.log("RESULT: DEBUG 4");
        workshopAddress = contract.address;
        console.log("RESULT: DEBUG 5");
        console.log("DATA: workshopAddress=" + workshopAddress);
        console.log("RESULT: DEBUG 6");
      }
    }
  }
);
console.log("RESULT: DEBUG 7");
while (txpool.status.pending > 0) {
}
console.log("RESULT: var1=" + workshop.var1());
console.log("RESULT: var2=" + workshop.var2());
console.log("RESULT: ");

// -----------------------------------------------------------------------------
var modifyVarssMessage = "Modifying Vars";
// -----------------------------------------------------------------------------
console.log("RESULT: --- " + modifyVarssMessage + " ---");
var modifyVars1Tx = workshop.setVar1("Hello, World!4567890123456789012345", {from: eth.accounts[0], gas: 100000});
var modifyVars2Tx = workshop.setVar2(456, {from: eth.accounts[0], gas: 100000});
while (txpool.status.pending > 0) {
}

console.log("RESULT: modifyVars1Tx=" + JSON.stringify(eth.getTransaction(modifyVars1Tx)));
console.log("RESULT: modifyVars1TxReceipt=" + JSON.stringify(eth.getTransactionReceipt(modifyVars1Tx)));
console.log("RESULT: modifyVars2Tx=" + JSON.stringify(eth.getTransaction(modifyVars2Tx)));
console.log("RESULT: modifyVars2TxReceipt=" + JSON.stringify(eth.getTransactionReceipt(modifyVars2Tx)));

console.log("RESULT: var1=" + workshop.var1());
console.log("RESULT: var2=" + workshop.var2());
console.log("RESULT: ");


console.log("RESULT: eth.accounts[0]: " + eth.accounts[0]);
console.log("RESULT: balance: " + web3.fromWei(eth.getBalance(eth.accounts[0]), "ether") + " ETH");
console.log("RESULT: hello");

EOF
```

<br />

<hr />

## JavaScript

<br />

<hr />

