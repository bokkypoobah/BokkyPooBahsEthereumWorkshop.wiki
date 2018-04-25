# Exercises And Notes For Workshop #50

Exercises and notes to go with workshop [#50 [Beginner] Back To The Basics](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/250096903/)

<br />

<hr />

## Table Of Contents

* [References](#references)
* [Geth JavaScript Console](#geth-javascript-console)

<br />

<hr />

## References

* http://remix.ethereum.org
* https://mycrypto.com/ or https://www.myetherwallet.com/
* https://github.com/bokkypoobah/BokkyPooBahsEthereumWorkshop/wiki/Workshop-%2331-%5BIntroduction%5D-Blockchains-&-Crypto-Safety,-And-Smart-Contracts-%231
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

```