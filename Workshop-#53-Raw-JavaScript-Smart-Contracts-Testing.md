Notes to go with [#53 \[Intermediate\] Raw JavaScript Smart Contracts Testing & Continuation of #50](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/250505904/).

<br />

<hr />

## Table Of Contents

* [References](#references)
* [Prerequisites](#prerequisites)
* [Directories And Files](#directories-and-files)
* [Run `geth` in `--dev` mode](#run-geth-in---dev-mode)
* [Create `00_runGeth.sh` Script To Execute `geth`](#create-00_rungethsh-script-to-execute-geth)
* [Create `01_runTest1.sh` To Execute The Test](#create-01_runtest1sh-to-execute-the-test)
* [Create `02_attach.sh` To Attach To The `geth` Instance](#create-02_attachsh-to-attach-to-the-geth-instance)
* [Create A Sample `Workshop.sol` Smart Contract](#create-a-sample-workshopsol-smart-contract)
* [Customise `01_runTest1.sh` To Only Display Data Of Interest]()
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

## Run `geth` in `--dev` mode

In `~/Projects/Workshop53/test`, run the following command, and type `exit` to return to your terminal command prompt. This will run `geth` in `--dev` mode with
a block time of 1 second, and the blockchain data will be stored in `~/Projects/Workshop53/test/testchain` subdirectory.

```sh
$ geth --dev --dev.period 1 --datadir ./testchain console
INFO [05-09|03:05:51] Maximum peer count                       ETH=25 LES=0 total=25
INFO [05-09|03:05:53] Using developer account                  address=0x223b07a19170754cf6414421c8c8633A47Bb1A0d
INFO [05-09|03:05:53] Starting peer-to-peer node               instance=Geth/v1.8.6-stable-12683fec/darwin-amd64/go1.10
INFO [05-09|03:05:53] Allocated cache and file handles         database=/Users/bok/Projects/Workshop53/test/testchain/geth/chaindata cache=768 handles=128
INFO [05-09|03:05:53] Writing custom genesis block 
...
INFO [05-09|03:05:53] Etherbase automatically configured       address=0x223b07a19170754cf6414421c8c8633A47Bb1A0d
INFO [05-09|03:05:53] Starting mining operation 
INFO [05-09|03:05:53] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=347.117µs
INFO [05-09|03:05:53] Successfully sealed new block            number=1 hash=60833f…cfbd4f
INFO [05-09|03:05:53] 🔨 mined potential block                  number=1 hash=60833f…cfbd4f
INFO [05-09|03:05:53] Commit new mining work                   number=2 txs=0 uncles=0 elapsed=351.32µs
INFO [05-09|03:05:54] Successfully sealed new block            number=2 hash=e58da5…aab844
INFO [05-09|03:05:54] 🔨 mined potential block                  number=2 hash=e58da5…aab844
> eth.accounts;
["0x223b07a19170754cf6414421c8c8633a47bb1a0d"]
> exit
INFO [05-09|03:06:06] IPC endpoint closed                      endpoint=/Users/bok/Projects/Workshop53/test/testchain/geth.ipc
...
INFO [05-09|03:06:06] whisper stopped 
```

<br />

Before issuing the `exit` command, you can try out other commands like those listed below:

```sh
> eth.getBalance(eth.accounts[0])
1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+77
> eth.blockNumber
233
```

<br />

<hr />

## Create `00_runGeth.sh` Script To Execute `geth`

Create the file `00_runGeth.sh` in your `~/Projects/Workshop53/test` subdirectory with the following contents:

```sh
#!/bin/sh

# Remove old blockchain data
rm -f ./testchain/geth/chaindata/*

geth --dev --dev.period 1 --datadir ./testchain console
```

After you have saved the file, run the following command to turn on the executable bit:

```sh
chmod 700 00_runGeth.sh
```

To execute your `00_runGeth.sh` script, type the following command in your terminal command line:

```sh
./00_runGeth.sh
```

<br />

<hr />

## Create `01_runTest1.sh` To Execute The Test

Create the file `01_runTest1.sh` in your `~/Projects/Workshop53/test` subdirectory with the following contents:

```sh
#!/bin/sh

geth --datadir ./testchain attach
```

After you have saved the file, run the following command to turn on the executable bit:

```sh
chmod 700 01_runTest1.sh
```

We will later add contents to this file to execute our desired tests.

<br />

<hr />

## Create `02_attach.sh` To Attach To The `geth` Instance

Create the file `02_attach.sh` in your `~/Projects/Workshop53/test` subdirectory by copying `01_runTest1.sh` into a new `02_attach.sh` file so we can use this to attach to the `geth` node.

You can type `./02_attach.sh` to attach to the `geth` instance started by the `00_runGeth.sh` script.

Open up a terminal and change to the `~/Projects/Workshop53/test` subdirectory. Run `./00_runGeth.sh` and leave this process running. You can later shut down the this process by typing
`exit` in the `geth` command line.

Open up a second terminal and change to the `~/Projects/Workshop53/test` subdirectory. You can test out the `./01_runTest1.sh` and `./02_attach.sh` scripts.

<br />

<hr />

## Create A Sample `Workshop.sol` Smart Contract

Create a sample `Workshop.sol` smart contract in your `~/Projects/Workshop53/contracts` subdirectory with the following contents:

```javascript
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

You can paste the content of this file into http://remix.ethereum.org to test it out.

<br />

<hr />

## Customise `01_runTest1.sh` To Only Display Data Of Interest

We now modify our `01_runTest1.sh` testing script to extract only the data we want to see:

```sh
#!/bin/sh

# Run `geth` with the commands between the `EOF` markers, searching for lines containing the `RESULT: ` text and remove this `RESULT: ` text from the displayed lines.
geth --datadir ./testchain attach << EOF | grep "RESULT: " | sed "s/RESULT: //"
// geth --datadir ./testchain attach << EOF

// Display the first account
console.log("RESULT: eth.accounts[0]: " + eth.accounts[0]);

// Display the balance of the first account
console.log("RESULT: balance: " + web3.fromWei(eth.getBalance(eth.accounts[0]), "ether") + " ETH");

// Display some text
console.log("RESULT: hello");

EOF
```

You can now run this script `./01_runTest1.sh` to display the following text:

```sh
$ ./01_runTest1.sh
eth.accounts[0]: 0x223b07a19170754cf6414421c8c8633a47bb1a0d
balance: 1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+59 ETH
hello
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

