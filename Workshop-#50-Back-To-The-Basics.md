Exercises and notes to go with workshop [#50 [Beginner] Back To The Basics](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/250096903/)

`geth`, the Go-Ethereum client can be downloaded from https://github.com/ethereum/go-ethereum/releases .

The exercises below use `geth --dev console` to run a local development blockchain. You can run your exercises on the Ropsten testnet using `geth --testnet console` and use the https://ropsten.etherscan.io/ block explorer. You can request for Ropsten testnet ethers from [here](https://www.reddit.com/r/ethdev/comments/87d454/the_new_new_if_you_need_some_ropsten_testnet/). Similarly, you can connect to the mainnet using `geth console` and use the https://etherscan.io/ block explorer, but you will have to spend real $ to acquire some real ethers.

<br />

<hr />

## Table Of Contents

* [References](#references)
* [Geth JavaScript Console](#geth-javascript-console)
* [Smart Contracts](#smart-contracts)
  * [Simple Example With No Constructor Arguments](#simple-example-with-no-constructor-arguments)
  * [Simple Example With One Constructor Argument](#simple-example-with-one-constructor-argument)
  * [Simple Example With Library](#simple-example-with-library)

<br />

<hr />

## References

* http://remix.ethereum.org
* https://mycrypto.com/ or https://www.myetherwallet.com/
* [Workshop #31 [Introduction] Blockchains & Crypto Safety, And Smart Contracts #1](https://github.com/bokkypoobah/BokkyPooBahsEthereumWorkshop/wiki/Workshop-%2331-%5BIntroduction%5D-Blockchains-&-Crypto-Safety,-And-Smart-Contracts-%231)
* https://ethereum.stackexchange.com/
* https://consensys.github.io/smart-contract-best-practices/
* https://github.com/ethereum/wiki/wiki/JavaScript-API

<br />

<hr />

## Geth JavaScript Console

Refer to [Web3 JavaScript app API for 0.2x.x](https://github.com/ethereum/wiki/wiki/JavaScript-API) for a list of commands.

```javascript
$ geth --dev console

// View all accounts - shows the dev account automatically created with lots of ethers, and this account is unlocked by default
> eth.accounts
["0xb974e9970dff246e475ec18128eba62af7fad203"]

// Lots of devnet ethers, in wei
> eth.getBalance(eth.accounts[0])
1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+77

// Lots of devnet ethers, in ether 
> web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")
1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+59

// Create a new account
> personal.newAccount("secretpassword")
"0xc76ab4d8d4997bc7eabed504634b6ae62f678403"

// View all accounts
> eth.accounts
["0xb974e9970dff246e475ec18128eba62af7fad203", "0xc76ab4d8d4997bc7eabed504634b6ae62f678403"]

// Send 123 ethers from the first account to the second account
> var tx = eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(123, "ether")})
INFO [04-25|14:22:20] Submitted transaction                    fullhash=0x5449ce0c8d089fcba5c806e6a8b1e38df6a8b2ed05b1b5ba3e6c81d6c00706e0 recipient=0xC76ab4d8D4997Bc7EABeD504634b6Ae62F678403
undefined

// View the transaction hash
> tx
"0x5449ce0c8d089fcba5c806e6a8b1e38df6a8b2ed05b1b5ba3e6c81d6c00706e0"
// Get transaction details
> eth.getTransaction(tx)
{
  blockHash: "0xf4f076128f9598d7a3df5c0973a6ebbe14ce14c275979f57d23a6fa07b621203",
  blockNumber: 2,
  from: "0xb974e9970dff246e475ec18128eba62af7fad203",
  gas: 90000,
  gasPrice: 1,
  hash: "0x5449ce0c8d089fcba5c806e6a8b1e38df6a8b2ed05b1b5ba3e6c81d6c00706e0",
  input: "0x",
  nonce: 1,
  r: "0xdb8703840faaaf68218b6d464df46667031dce2f69c60188c001b4d509018ee9",
  s: "0x20e7d3ba92241d0ffd2cbb7af133dcdd93811b30effbbc2c07a344ee8830cc69",
  to: "0xc76ab4d8d4997bc7eabed504634b6ae62f678403",
  transactionIndex: 0,
  v: "0xa96",
  value: 123000000000000000000
}

// View transaction receipt
> eth.getTransactionReceipt(tx)
{
  blockHash: "0xf4f076128f9598d7a3df5c0973a6ebbe14ce14c275979f57d23a6fa07b621203",
  blockNumber: 2,
  contractAddress: null,
  cumulativeGasUsed: 21000,
  from: "0xb974e9970dff246e475ec18128eba62af7fad203",
  gasUsed: 21000,
  logs: [],
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  status: "0x1",
  to: "0xc76ab4d8d4997bc7eabed504634b6ae62f678403",
  transactionHash: "0x5449ce0c8d089fcba5c806e6a8b1e38df6a8b2ed05b1b5ba3e6c81d6c00706e0",
  transactionIndex: 0
}

// View second account balance, in ether
> web3.fromWei(eth.getBalance(eth.accounts[1]), "ether")
123

// Send 1 ether from the second account to the first account - failure as the second account is locked
> var tx1 = eth.sendTransaction({from: eth.accounts[1], to: eth.accounts[0], value: web3.toWei(1, "ether")})
Error: authentication needed: password or unlock
    at web3.js:3143:20
    at web3.js:6347:15
    at web3.js:5081:36
    at <anonymous>:1:11

// Unlock the second account. Account stays unlocked for a period of time
> personal.unlockAccount(eth.accounts[1], "secretpassword")
true

// Send 1 ether from the second account to the first account - success this time as the account is unlocked
> var tx1 = eth.sendTransaction({from: eth.accounts[1], to: eth.accounts[0], value: web3.toWei(1, "ether")})
INFO [04-25|14:27:57] Submitted transaction                    fullhash=0xe08ee79e62263835e2ee474ac8af378db79de36b51964c54f1d3bd8e3398baa0 recipient=0xb974E9970DFf246E475ec18128EBa62af7Fad203
undefined

// Turn up the debugging information
> debug.verbosity(6)
TRACE[04-25|14:29:35]                                          msg="<-readResp: response {\"jsonrpc\":\"2.0\",\"id\":37,\"result\":null}"

// Send another transaction
> var tx2 = eth.sendTransaction({from: eth.accounts[1], to: eth.accounts[0], value: web3.toWei(1, "ether")})
TRACE[04-25|14:29:43]                                          msg="sending {\"jsonrpc\":\"2.0\",\"id\":38,\"method\":\"eth_accounts\",\"params\":[]}"
TRACE[04-25|14:29:43]                                          msg="<-readResp: response {\"jsonrpc\":\"2.0\",\"id\":38,\"result\":[\"0xb974e9970dff246e475ec18128eba62af7fad203\",\"0xc76ab4d8d4997bc7eabed504634b6ae62f678403\"]}"
TRACE[04-25|14:29:43]                                          msg="sending {\"jsonrpc\":\"2.0\",\"id\":39,\"method\":\"eth_accounts\",\"params\":[]}"
TRACE[04-25|14:29:43]                                          msg="<-readResp: response {\"jsonrpc\":\"2.0\",\"id\":39,\"result\":[\"0xb974e9970dff246e475ec18128eba62af7fad203\",\"0xc76ab4d8d4997bc7eabed504634b6ae62f678403\"]}"
TRACE[04-25|14:29:43]                                          msg="sending {\"jsonrpc\":\"2.0\",\"id\":40,\"method\":\"eth_sendTransaction\",\"params\":[{\"from\":\"0xc76ab4d8d4997bc7eabed504634b6ae62f678403\",\"to\":\"0xb974e9970dff246e475ec18128eba62af7fad203\",\"value\":\"0xde0b6b3a7640000\"}]}"
TRACE[04-25|14:29:43] Pooled new future transaction            hash=c36b04…0a8904 from=0xC76ab4d8D4997Bc7EABeD504634b6Ae62F678403 to=0xb974E9970DFf246E475ec18128EBa62af7Fad203
TRACE[04-25|14:29:43] Promoting queued transaction             hash=c36b04…0a8904
INFO [04-25|14:29:43] Submitted transaction                    fullhash=0xc36b04626ad8a5797e10434831f72c2c341c0dc6426e86463fdaa7546b0a8904 recipient=0xb974E9970DFf246E475ec18128EBa62af7Fad203
TRACE[04-25|14:29:43] Broadcast transaction                    hash=c36b04…0a8904 recipients=0
TRACE[04-25|14:29:43]                                          msg="<-readResp: response {\"jsonrpc\":\"2.0\",\"id\":40,\"result\":\"0xc36b04626ad8a5797e10434831f72c2c341c0dc6426e86463fdaa7546b0a8904\"}"
undefined
> INFO [04-25|14:29:43] Commit new mining work                   number=4 txs=1 uncles=0 elapsed=157.129µs
TRACE[04-25|14:29:43] Waiting for slot to sign and propagate   delay=-15.789ms
INFO [04-25|14:29:43] Successfully sealed new block            number=4 hash=de23d9…30d91c
DEBUG[04-25|14:29:43] Trie cache stats after commit            misses=0 unloads=0
TRACE[04-25|14:29:43] Propagated block                         hash=de23d9…30d91c recipients=0 duration=2562047h47m16.854s
INFO [04-25|14:29:43] 🔨 mined potential block                  number=4 hash=de23d9…30d91c
DEBUG[04-25|14:29:43] Reinjecting stale transactions           count=0
TRACE[04-25|14:29:43] Removed old pending transaction          hash=c36b04…0a8904
TRACE[04-25|14:29:43] Announced block                          hash=de23d9…30d91c recipients=0 duration=2562047h47m16.854s
INFO [04-25|14:29:43] Commit new mining work                   number=5 txs=0 uncles=0 elapsed=465.184µs
WARN [04-25|14:29:43] Block sealing failed                     err="waiting for transactions"
DEBUG[04-25|14:29:51] Recalculated downloader QoS values       rtt=20s confidence=1.000 ttl=1m0s
DEBUG[04-25|14:30:11] Recalculated downloader QoS values       rtt=20s confidence=1.000 ttl=1m0s
DEBUG[04-25|14:30:31] Recalculated downloader QoS values       rtt=20s confidence=1.000 ttl=1m0s
DEBUG[04-25|14:30:51] Recalculated downloader QoS values       rtt=20s confidence=1.000 ttl=1m0s

// Turn down the debugging information
> debug.verbosity(3)
TRACE[04-25|14:32:05]                                          msg="sending {\"jsonrpc\":\"2.0\",\"id\":41,\"method\":\"debug_verbosity\",\"params\":[3]}"

// Control-D or exit to exit
> exit
```

<br />

<hr />

## Smart Contracts

### Simple Example With No Constructor Arguments

```javascript
// Minimum compiler version
pragma solidity ^0.4.22;

// ----------------------------------------------------------------------------
// Simple Example 1
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Simple Example 1
// ----------------------------------------------------------------------------
contract SimpleExampleWithNoConstructorArguments {

    uint public variable1;

    event FunctionCalled(string message, uint variable1);

    constructor() public {
        variable1 = 1;
    }

    function setVariable1(uint _variable1) public {
        variable1 = _variable1;
        emit FunctionCalled("setVariable1", variable1);
    }

    function getVariable1() public view returns (uint) {
        return variable1;
    }
}
```

<br />

#### Bytecode

```
608060405234801561001057600080fd5b506001600055610157806100256000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a723058202ee9abc66c3d6f534e5da8d37f9bd1042869255d5615e621b7f8215f0432787d0029
```

<br />

#### Geth Deployment

```javascript
var simpleexamplewithnoconstructorargumentsContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"variable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithnoconstructorarguments = simpleexamplewithnoconstructorargumentsContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x608060405234801561001057600080fd5b506001600055610157806100256000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a723058202ee9abc66c3d6f534e5da8d37f9bd1042869255d5615e621b7f8215f0432787d0029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

<br />

<hr />

### Simple Example With One Constructor Argument

```javascript
// Minimum compiler version
pragma solidity ^0.4.22;

// ----------------------------------------------------------------------------
// Simple Example 2
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Simple Example 2
// ----------------------------------------------------------------------------
contract SimpleExampleWithOneConstructorArgument {

    uint public variable1;

    event FunctionCalled(string message, uint variable1);

    constructor(uint _variable1) public {
        variable1 = _variable1;
    }

    function setVariable1(uint _variable1) public {
        variable1 = _variable1;
        emit FunctionCalled("setVariable1", variable1);
    }

    function getVariable1() public view returns (uint) {
        return variable1;
    }
}
```

<br />

#### Bytecode

```
608060405234801561001057600080fd5b5060405160208061018b8339810160405251600055610157806100346000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a72305820d9e715ad1853eec267fdd2f8a1a67cc87876ef2ed414a47c3f440e1c9972d3900029
```

<br />

#### Geth Deployment

```javascript
var _variable1 = /* var of type uint256 here */ ;
var simpleexamplewithoneconstructorargumentContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"variable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_variable1","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithoneconstructorargument = simpleexamplewithoneconstructorargumentContract.new(
   _variable1,
   {
     from: web3.eth.accounts[0], 
     data: '0x608060405234801561001057600080fd5b5060405160208061018b8339810160405251600055610157806100346000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a72305820d9e715ad1853eec267fdd2f8a1a67cc87876ef2ed414a47c3f440e1c9972d3900029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Set variable and deploy:

```javascript
var _variable1 = "123"/* var of type uint256 here */ ;
var simpleexamplewithoneconstructorargumentContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"variable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_variable1","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithoneconstructorargument = simpleexamplewithoneconstructorargumentContract.new(
   _variable1,
   {
     from: web3.eth.accounts[0],
     data: '0x608060405234801561001057600080fd5b5060405160208061018b8339810160405251600055610157806100346000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a72305820d9e715ad1853eec267fdd2f8a1a67cc87876ef2ed414a47c3f440e1c9972d3900029',
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Check transaction data sent with generated transaction hash after deployment. Note the additional data `000000000000000000000000000000000000000000000000000000000000007b` at the end of the deployed bytecode - this represents the arguments to the
constructor.

```javascript
> eth.getTransaction("0xe6ed86eaee7106da46be41731721fdba7ab205986198ff046d4bebff4d56a850")
{
  blockHash: "0x6e32b3fa3e20255dd58415876feb8a6eb6768328aae747f2b5fd4dc1297de294",
  blockNumber: 5,
  from: "0xb974e9970dff246e475ec18128eba62af7fad203",
  gas: 4700000,
  gasPrice: 1,
  hash: "0xe6ed86eaee7106da46be41731721fdba7ab205986198ff046d4bebff4d56a850",
  input: "0x608060405234801561001057600080fd5b5060405160208061018b8339810160405251600055610157806100346000396000f3006080604052600436106100565763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416637de7beaa811461005b578063a4ff778d14610075578063c4ceb0f21461009c575b600080fd5b34801561006757600080fd5b506100736004356100b1565b005b34801561008157600080fd5b5061008a61011f565b60408051918252519081900360200190f35b3480156100a857600080fd5b5061008a610125565b60008190556040805160208101839052818152600c818301527f7365745661726961626c65310000000000000000000000000000000000000000606082015290517fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e69181900360800190a150565b60005490565b600054815600a165627a7a72305820d9e715ad1853eec267fdd2f8a1a67cc87876ef2ed414a47c3f440e1c9972d3900029000000000000000000000000000000000000000000000000000000000000007b",
  nonce: 2,
  r: "0x76ba0815e308be134602ec9bdf29453172d3464fd3a4aee638ba28e39461676a",
  s: "0x5b47a41ab35e7050673c0b0adae513cf91d6f0fed4df68772ee5a57457c01e19",
  to: null,
  transactionIndex: 0,
  v: "0xa96",
  value: 0
}
```

Interacting with the deployed contract:

```javascript
// Call getter function
> simpleexamplewithoneconstructorargument.getVariable1()
123

// Set variable1
> simpleexamplewithoneconstructorargument.setVariable1(666, {from: eth.accounts[0]});
INFO [04-27|15:16:13] Submitted transaction                    fullhash=0xe539dd22ad9766c4171366f5389a241508c1c8408caf8eae436e586034977571 recipient=0x7fE8b8Da85eaaefA26cDce15490C72De370D679A
"0xe539dd22ad9766c4171366f5389a241508c1c8408caf8eae436e586034977571"

// Call getter function
> simpleexamplewithoneconstructorargument.getVariable1()
666

// Get public variable1
> simpleexamplewithoneconstructorargument.variable1()
666
```

<br />

<hr />

### Simple Example With Library

Deploying a library and a smart contract that depends on the library is a little bit more complicated. You will have to deploy the library and note down the deployment address. Placeholders in the bytecode of the smart contract will then have to be substituted with the library address, for the smart contract to be able to refer to the library.

**Note that this only works with Solidity 0.4.19 in Remix**, and with the `geth` method of deployment.

See also [Possible Library Linkage problem on deployed contract at `remix-alpha`, that actually works on JavaScript mode](https://ethereum.stackexchange.com/questions/45564/possible-library-linkage-problem-on-deployed-contract-at-remix-alpha-that-act).

```
// Minimum compiler version
pragma solidity ^0.4.19;

// ----------------------------------------------------------------------------
// Simple Example 3
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


library SimpleLibrary {
    struct Data {
        uint variable1;
    }
    
    function set(Data storage self, uint _variable1) public {
        self.variable1 = _variable1;
    }
    function addOne(Data storage self) public {
        self.variable1++;
    }
    function minusOne(Data storage self) public {
        self.variable1--;
    }
}


// ----------------------------------------------------------------------------
// Simple Example 3
// ----------------------------------------------------------------------------
contract SimpleExampleWithLibrary {
    using SimpleLibrary for SimpleLibrary.Data;

    SimpleLibrary.Data data;

    event FunctionCalled(string message, uint variable1);

    function SimpleExampleWithLibrary() public {
        data.set(123);
    }

    function setVariable1(uint _variable1) public {
        data.set(_variable1);
        FunctionCalled("setVariable1", _variable1);
    }

    function addOne() public {
        data.addOne();
    }
    function minusOne() public {
        data.minusOne();
    }
    function getVariable1() public view returns (uint) {
        return data.variable1;
    }
}
```

In Remix, deploy *SimpleLibrary*, then *SimpleExampleWithLibrary*. When using Solidity 0.4.19, the library is
automatically linked into *SimpleExampleWithLibrary*. The following section will use `geth` for deployment.


<br />

#### Bytecode

**SimpleLibrary**

```
6060604052341561000f57600080fd5b60ba8061001d6000396000f30060606040526004361060525763ffffffff7c0100000000000000000000000000000000000000000000000000000000600035041663b29357c281146057578063dd65da4b146065578063eef70f2814606e575b600080fd5b60636004356024356077565b005b6063600435607b565b60636004356085565b9055565b8054600019019055565b805460010190555600a165627a7a72305820585aa9dbf1ed36c13cd324919e3cabf89577c77fb855dd6199739bc6f06165e50029
```

<br />

**SimpleExampleWithLibrary**

Note that the text `__browser/Untitled.sol:SimpleLibrary____` has to be replaced with the library deployment address
(minus the leading `0x` characters).

```javascript
6060604052341561000f57600080fd5b73__browser/Untitled.sol:SimpleLibrary____63b29357c26000607b6040517c010000000000000000000000000000000000000000000000000000000063ffffffff85160281526004810192909252602482015260440160006040518083038186803b151561007f57600080fd5b6102c65a03f4151561009057600080fd5b50505061026f806100a26000396000f3006060604052600436106100485763ffffffff60e060020a6000350416636057d3ee811461004d5780636622d274146100625780637de7beaa14610075578063a4ff778d1461008b575b600080fd5b341561005857600080fd5b6100606100b0565b005b341561006d57600080fd5b610060610116565b341561008057600080fd5b610060600435610166565b341561009657600080fd5b61009e61023d565b60405190815260200160405180910390f35b73__browser/Untitled.sol:SimpleLibrary____63eef70f28600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b6102c65a03f4151561011157600080fd5b505050565b73__browser/Untitled.sol:SimpleLibrary____63dd65da4b600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b73__browser/Untitled.sol:SimpleLibrary____63b29357c260008360405160e060020a63ffffffff85160281526004810192909252602482015260440160006040518083038186803b15156101bc57600080fd5b6102c65a03f415156101cd57600080fd5b5050507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e68160405160208101919091526040808252600c818301527f7365745661726961626c6531000000000000000000000000000000000000000060608301526080909101905180910390a150565b600054905600a165627a7a7230582058efa756e4ed8a9a99f04597e64146d11b782a07ee89dcabd6ba46f888df53c20029
```

<br />

#### Geth Deployment

**SimpleLibrary**

```javascript
var simplelibraryContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"},{"name":"_variable1","type":"uint256"}],"name":"set","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"}],"name":"minusOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"}],"name":"addOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"}]);
var simplelibrary = simplelibraryContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x6060604052341561000f57600080fd5b60ba8061001d6000396000f30060606040526004361060525763ffffffff7c0100000000000000000000000000000000000000000000000000000000600035041663b29357c281146057578063dd65da4b146065578063eef70f2814606e575b600080fd5b60636004356024356077565b005b6063600435607b565b60636004356085565b9055565b8054600019019055565b805460010190555600a165627a7a72305820585aa9dbf1ed36c13cd324919e3cabf89577c77fb855dd6199739bc6f06165e50029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Deploy the above and note the contract address after deployment:

```javascript
INFO [04-28|02:03:46] Submitted contract creation              fullhash=0xc83c198b8b9a7dd8ea412208c04344df153ec18201dbed76b240b21c46719d10 contract=0xAdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c
```

<br />

**SimpleExampleWithLibrary**

Following is the deployment code from Remix:

```javascript
var simpleexamplewithlibraryContract = web3.eth.contract([{"constant":false,"inputs":[],"name":"addOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"minusOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithlibrary = simpleexamplewithlibraryContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x6060604052341561000f57600080fd5b73__browser/Untitled.sol:SimpleLibrary____63b29357c26000607b6040517c010000000000000000000000000000000000000000000000000000000063ffffffff85160281526004810192909252602482015260440160006040518083038186803b151561007f57600080fd5b6102c65a03f4151561009057600080fd5b50505061026f806100a26000396000f3006060604052600436106100485763ffffffff60e060020a6000350416636057d3ee811461004d5780636622d274146100625780637de7beaa14610075578063a4ff778d1461008b575b600080fd5b341561005857600080fd5b6100606100b0565b005b341561006d57600080fd5b610060610116565b341561008057600080fd5b610060600435610166565b341561009657600080fd5b61009e61023d565b60405190815260200160405180910390f35b73__browser/Untitled.sol:SimpleLibrary____63eef70f28600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b6102c65a03f4151561011157600080fd5b505050565b73__browser/Untitled.sol:SimpleLibrary____63dd65da4b600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b73__browser/Untitled.sol:SimpleLibrary____63b29357c260008360405160e060020a63ffffffff85160281526004810192909252602482015260440160006040518083038186803b15156101bc57600080fd5b6102c65a03f415156101cd57600080fd5b5050507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e68160405160208101919091526040808252600c818301527f7365745661726961626c6531000000000000000000000000000000000000000060608301526080909101905180910390a150565b600054905600a165627a7a7230582058efa756e4ed8a9a99f04597e64146d11b782a07ee89dcabd6ba46f888df53c20029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```



Edit the deployment code above to replace `__browser/Untitled.sol:SimpleLibrary____` with `AdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c` and execute the script in `geth`:

```javascript
var simpleexamplewithlibraryContract = web3.eth.contract([{"constant":false,"inputs":[],"name":"addOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"minusOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithlibrary = simpleexamplewithlibraryContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x6060604052341561000f57600080fd5b73AdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c63b29357c26000607b6040517c010000000000000000000000000000000000000000000000000000000063ffffffff85160281526004810192909252602482015260440160006040518083038186803b151561007f57600080fd5b6102c65a03f4151561009057600080fd5b50505061026f806100a26000396000f3006060604052600436106100485763ffffffff60e060020a6000350416636057d3ee811461004d5780636622d274146100625780637de7beaa14610075578063a4ff778d1461008b575b600080fd5b341561005857600080fd5b6100606100b0565b005b341561006d57600080fd5b610060610116565b341561008057600080fd5b610060600435610166565b341561009657600080fd5b61009e61023d565b60405190815260200160405180910390f35b73AdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c63eef70f28600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b6102c65a03f4151561011157600080fd5b505050565b73AdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c63dd65da4b600060405160e060020a63ffffffff8416028152600481019190915260240160006040518083038186803b151561010057600080fd5b73AdAf86dCDfa481a1e6d7fE62F85EACcf516dE48c63b29357c260008360405160e060020a63ffffffff85160281526004810192909252602482015260440160006040518083038186803b15156101bc57600080fd5b6102c65a03f415156101cd57600080fd5b5050507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e68160405160208101919091526040808252600c818301527f7365745661726961626c6531000000000000000000000000000000000000000060608301526080909101905180910390a150565b600054905600a165627a7a7230582058efa756e4ed8a9a99f04597e64146d11b782a07ee89dcabd6ba46f888df53c20029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

And after deployment, interact with the contract:

```javascript
Contract mined! address: 0x80b104fb6a2af69fa1749dbaf784a92fdcd8083f transactionHash: 0xc6a744ad52e64a0cb5fb300073de7b48f1177ee821d4732ba9c30d6efb93f0e3

// Check value
> simpleexamplewithlibrary.getVariable1()
123

// Set value
> simpleexamplewithlibrary.setVariable1(456, {from: eth.accounts[0]});
INFO [04-28|02:10:17] Submitted transaction                    fullhash=0x9146e9cdfca5f6781404712933f8c72f0ffd859212d65a8a8aeeb57ddd18a810 recipient=0x80B104fB6A2af69FA1749DBaf784A92FDCD8083f
"0x9146e9cdfca5f6781404712933f8c72f0ffd859212d65a8a8aeeb57ddd18a810"

// Check value
> simpleexamplewithlibrary.getVariable1()
456
```
