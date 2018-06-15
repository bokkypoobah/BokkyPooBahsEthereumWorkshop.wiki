Exercise for [#62 [Beginner/Intermediate] Tokens, Tokens, Tokens And Even More Tokens](https://www.meetup.com/BokkyPooBahs-Ethereum-Workshop/events/251614425/).

The exercises below will show you the ability for buggy/subversive token contracts to cause unintended behaviour in calling smart contracts, and proposes additional checks for smart contracts to handle the deposit and withdrawal of tokens from unknown token contracts.

In the Bad token, both `transfer(...)` and `transferFrom(...)` functions do not throw an error if there is insufficient balance to transfer, and always return *true*.

In the Partially Bad token, `transfer(...)` does not return a status and does not throw an error. `transferFrom(...)` will always return true.

From [ERC20](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md), if the transfer is successful, both `transfer(...)` and `transferFrom(...)` should return true. Otherwise these functions should throw an error, or return false.

<br />

<hr />

## Table Of Contents

* [Exercises](#exercises)
  * [Addresses](#addresses)
  * [TokenBank For Solidity 0.4.18 Address And ABI](#tokenbank-for-solidity-0418-address-and-abi)
  * [TokenBank For Solidity 0.4.24 Address And ABI](#tokenbank-for-solidity-0424-address-and-abi)
  * [TokenBank For Solidity 0.4.24 With Checks Address And ABI](#tokenbank-for-solidity-0424-with-checks-address-and-abi)
  * [Good Token Address And ABI](#good-token-address-and-abi)
  * [Bad Token Address And ABI](#bad-token-address-and-abi)
  * [Partially Bad Token Address And ABI](#partially-bad-token-address-and-abi)
* [TokenBank For Solidity 0.4.18](#tokenbank-for-solidity-0418)
* [TokenBank For Solidity 0.4.24](#tokenbank-for-solidity-0424)
* [TokenBank For Solidity 0.4.24 With Checks](#tokenbank-for-solidity-0424-with-checks)
* [Good Token](#good-token)
* [Bad Token](#bad-token)
* [Partially Bad Token](#partially-bad-token)

<br />

<hr />

## Exercises

The first 2 versions of TokenBank allow you to `depositTokens(tokenAddress, tokens)` and `withdrawTokens(tokenAddress, tokens)`. After depositing tokens you should be able to check your token balance by calling `balanceOf(tokenAddress, {your address})`.

Note that you have to call `token.approve(tokenBankAddress, tokens)` before being able to call `depositTokens(tokenAddress, tokens)`.

* Get some Ropsten testnet ethers (RtETH) from a faucet, or ping the workshop channnel
* Get some GOOD tokens by calling `GoodToken.drip()`
* Get some BAD tokens by calling `BadToken.drip()`
* Get some PBAD tokens by calling `PartiallyBadToken.drip()`
* See if you can trick the 0.4.18 version of TokenBank with GOOD, BAD  and/or PBAD tokens
* See if you can trick the 0.4.24 version of TokenBank with GOOD, BAD  and/or PBAD tokens

Reference - [Missing return value bug — At least 130 tokens affected](https://medium.com/coinmonks/missing-return-value-bug-at-least-130-tokens-affected-d67bf08521ca)

<br />

### You can trick TokenBank 0.4.18 that it has received an insane number of BAD tokens

* You should be able to trick TokenBank For Solidity 0.4.18, telling it that you have deposited an insane number of BAD tokens - [0xc43e1d0b](https://ropsten.etherscan.io/tx/0xc43e1d0bf8e8dca8c7fba9b1f70aae2d5aeecc900a50d3c01c910797a1897be8)
  > EtherScan Read Contract for 0xecE242322e168C46D032F35964C2db4c5326907c [TokenBank 0.4.18]
  > 
  > balanceOf(0x765CE7065813aaD399D5d2576f19Aae9d53eBBec [BAD token], 0x064a1f91d69de5d7590645f1e812003057c61e73 [Bokky's Account]) gives 2000000000000000000000000 [2,000,000 BADs]
* TokenBank for Solidity 0.4.24 will instead throw an error if you try using the BAD token contract with it - [0x1cae298a](https://ropsten.etherscan.io/tx/0x1cae298a12335dcf8062359a38c549364e6277d1a7fd7f5e893e08f60a1a219e). This is because the missing return status from the BAD token `transferFrom(...)` will be treated as *false* causing `depositToken(...)` to fail

<br />

### You cannot deposit or withdraw BAD tokens to TokenBank 0.4.24

Try this exercise

<br />

### You can deposit PBAD tokens to TokenBank 0.4.24 but cannot withdraw them

* Deposit PBAD tokens to TokenBank 0.4.24 and try withdrawing it. Your PBAD tokens may be locked in TokenBank 0.4.24 forever
  * PBAD `approve(0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4 [TokenBank 0.4.24.], 1000000000000000000 [1 PBAD])` for 1 token to be spent by TokenBank 0.4.24 - [0x8f8366a3](https://ropsten.etherscan.io/tx/0x8f8366a33784f27ea636fdb029ff952beffd2f0a65131ad0b3547aec39cf6930)
  * TokenBank 0.4.24 `depositTokens(0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56 [PBAD], 1000000000000000000 [1 PBAD])` - [0x4818f925](https://ropsten.etherscan.io/tx/0x4818f9255dc93319d4af285604c2437f1a729b4b0321c48c7934b5b13fb245e9)
  * TokenBank 0.4.24 `withdrawTokens(0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56 [PBAD], 500000000000000000 [0.5 PBAD])` will fail - [0xea6de16f](https://ropsten.etherscan.io/tx/0xea6de16fbba7cf85921f8b28ed35aaa738b650a8e5b81c3c01a7aaecb0385cc9)

<br />

### TokenBank 0.4.24 With Checks Should Work Correctly

For all three GOOD, BAD and PBAD token contracts.

Test it out.

Note that the BAD (0x765CE7065813aaD399D5d2576f19Aae9d53eBBec) and PBAD (0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56) token contracts addresses have been enabled by calling `enableImpairedTokenContract(...)`, in [0x9523c6ff](https://ropsten.etherscan.io/tx/0x9523c6ffa91f609f9917b44a5a3fca901eb9d0a86438e40cba40d70151b1020d) and [0x449aafc9](https://ropsten.etherscan.io/tx/0x449aafc97e326f33bc3211e5202bd707b685b80de9cd0d9af3fd9b22cd0bb895) respectively.

<br />

### Addresses

* [TokenBank For Solidity 0.4.18](https://ropsten.etherscan.io/address/0xecE242322e168C46D032F35964C2db4c5326907c#code) - [0xecE242322e168C46D032F35964C2db4c5326907c](https://ropsten.etherscan.io/address/0xecE242322e168C46D032F35964C2db4c5326907c)
* [TokenBank For Solidity 0.4.24](https://ropsten.etherscan.io/address/0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4#code) - [0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4](https://ropsten.etherscan.io/address/0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4)
* [TokenBank For Solidity 0.4.24 With Checks](https://ropsten.etherscan.io/address/0xc088b2945129b223abfe2642bd8f0c9b79053a9d#code) - [0xc088b2945129b223abfe2642bd8f0c9b79053a9d](https://ropsten.etherscan.io/address/0xc088b2945129b223abfe2642bd8f0c9b79053a9d)
* [Good Token](https://ropsten.etherscan.io/address/0xd33428f2ABDf06c75e7e51787978420EEb8D2f46#code) - [0xd33428f2ABDf06c75e7e51787978420EEb8D2f46](https://ropsten.etherscan.io/address/0xd33428f2ABDf06c75e7e51787978420EEb8D2f46) - [token explorer](https://ropsten.etherscan.io/token/0xd33428f2abdf06c75e7e51787978420eeb8d2f46)
* [Bad Token](https://ropsten.etherscan.io/address/0x765CE7065813aaD399D5d2576f19Aae9d53eBBec#code) - [0x765CE7065813aaD399D5d2576f19Aae9d53eBBec](https://ropsten.etherscan.io/address/0x765CE7065813aaD399D5d2576f19Aae9d53eBBec) - [token explorer](https://ropsten.etherscan.io/token/0x765CE7065813aaD399D5d2576f19Aae9d53eBBec)
* [Partially Bad Token](https://ropsten.etherscan.io/address/0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56#code) - [0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56](https://ropsten.etherscan.io/address/0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56) - [token explorer](https://ropsten.etherscan.io/token/0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56)

<br />

### TokenBank For Solidity 0.4.18 Address And ABI

> 0xecE242322e168C46D032F35964C2db4c5326907c

> [{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"}]

<br />

### TokenBank For Solidity 0.4.24 Address And ABI

> 0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4

> [{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"}]

<br />

### TokenBank For Solidity 0.4.24 With Checks Address And ABI

> 0xc088B2945129B223abfE2642bD8f0c9B79053a9D

> [{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"enabled","type":"bool"}],"name":"enableImpairedTokenContract","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]

<br />

### Good Token Address And ABI

> 0xd33428f2ABDf06c75e7e51787978420EEb8D2f46

> [{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"},{"name":"data","type":"bytes"}],"name":"approveAndCall","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferAnyERC20Token","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"}]

<br />

### Bad Token Address And ABI

> 0x765CE7065813aaD399D5d2576f19Aae9d53eBBec

> [{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]

<br />

### Partially Bad Token Address And ABI

> 0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56

> [{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]

<br />

<hr />

## TokenBank For Solidity 0.4.18

```javascript
pragma solidity 0.4.18;

// ----------------------------------------------------------------------------
// TokenBank 0.4.18 - To demonstrate deposit and withdrawal of tokens
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Safe maths
// ----------------------------------------------------------------------------
library SafeMath {
    function add(uint a, uint b) internal pure returns (uint c) {
        c = a + b;
        require(c >= a);
    }
    function sub(uint a, uint b) internal pure returns (uint c) {
        require(b <= a);
        c = a - b;
    }
    function mul(uint a, uint b) internal pure returns (uint c) {
        c = a * b;
        require(a == 0 || c / a == b);
    }
    function div(uint a, uint b) internal pure returns (uint c) {
        require(b > 0);
        c = a / b;
    }
}


// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function transfer(address to, uint tokens) public returns (bool success);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}


contract TokenBank {
    using SafeMath for uint;

    mapping(address => mapping(address => uint)) public balances;

    event TokensDeposited(address depositor, address tokenAddress, uint tokens, uint balanceAfter);
    event TokensWithdrawn(address withdrawer, address tokenAddress, uint tokens, uint balanceAfter);

    function depositTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        require(ERC20Interface(tokenAddress).transferFrom(msg.sender, this, tokens));
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].add(tokens);
        TokensDeposited(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function withdrawTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        require(balances[tokenAddress][msg.sender] >= tokens);
        require(ERC20Interface(tokenAddress).transfer(msg.sender, tokens));
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].sub(tokens);
        TokensWithdrawn(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function balanceOf(address tokenAddress, address tokenOwner) public view returns (uint tokens) {
        return balances[tokenAddress][tokenOwner];
    }
}
```

<br />

```javascript
var tokenbankContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"}]);
var tokenbank = tokenbankContract.new(
   {
     from: web3.eth.accounts[1], 
     data: '0x6060604052341561000f57600080fd5b6104868061001e6000396000f3006060604052600436106100485763ffffffff60e060020a60003504166306b091f9811461004d57806366168bd714610071578063c23f001f14610093578063f7888aec146100ca575b600080fd5b341561005857600080fd5b61006f600160a060020a03600435166024356100ef565b005b341561007c57600080fd5b61006f600160a060020a0360043516602435610282565b341561009e57600080fd5b6100b8600160a060020a03600435811690602435166103f0565b60405190815260200160405180910390f35b34156100d557600080fd5b6100b8600160a060020a036004358116906024351661040a565b600160a060020a0382161580159061010657508015155b151561011157600080fd5b600160a060020a0380831660009081526020818152604080832033909416835292905220548190101561014357600080fd5b81600160a060020a031663a9059cbb338360006040516020015260405160e060020a63ffffffff8516028152600160a060020a0390921660048301526024820152604401602060405180830381600087803b15156101a057600080fd5b6102c65a03f115156101b157600080fd5b5050506040518051905015156101c657600080fd5b600160a060020a0380831660009081526020818152604080832033909416835292905220546101fb908263ffffffff61043516565b600160a060020a03838116600090815260208181526040808320339485168452909152908190208390557f6b83b455c317523498e4e86849438d4356ad79ba6b355a5e6d5bc05eca6c780f92859185919051600160a060020a0394851681529290931660208301526040808301919091526060820192909252608001905180910390a15050565b600160a060020a0382161580159061029957508015155b15156102a457600080fd5b81600160a060020a03166323b872dd33308460006040516020015260405160e060020a63ffffffff8616028152600160a060020a0393841660048201529190921660248201526044810191909152606401602060405180830381600087803b151561030e57600080fd5b6102c65a03f1151561031f57600080fd5b50505060405180519050151561033457600080fd5b600160a060020a038083166000908152602081815260408083203390941683529290522054610369908263ffffffff61044a16565b600160a060020a03838116600090815260208181526040808320339485168452909152908190208390557f9d572f819ae4f4b4839dda54bcb4cc8d7c2f0a67807db864716b20eafb51535992859185919051600160a060020a0394851681529290931660208301526040808301919091526060820192909252608001905180910390a15050565b600060208181529281526040808220909352908152205481565b600160a060020a03808316600090815260208181526040808320938516835292905220545b92915050565b60008282111561044457600080fd5b50900390565b8181018281101561042f57600080fd00a165627a7a723058205251b53286936bf8b383166c139fcb63760870b620a28ac98b31030eda4512880029', 
     gas: '1000000',
     gasPrice: web3.toWei(10, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})

// INFO [06-11|15:03:44] Submitted contract creation              fullhash=0x1c7956330f541ec913aa483b2879bea68c2313609edac3bc73ba234082448f54 contract=0xecE242322e168C46D032F35964C2db4c5326907c
```

Deployed to https://ropsten.etherscan.io/address/0xecE242322e168C46D032F35964C2db4c5326907c#code

<br />

<hr />

## TokenBank For Solidity 0.4.24

```javascript
pragma solidity 0.4.24;

// ----------------------------------------------------------------------------
// TokenBank 0.4.24 - To demonstrate deposit and withdrawal of tokens
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Safe maths
// ----------------------------------------------------------------------------
library SafeMath {
    function add(uint a, uint b) internal pure returns (uint c) {
        c = a + b;
        require(c >= a);
    }
    function sub(uint a, uint b) internal pure returns (uint c) {
        require(b <= a);
        c = a - b;
    }
    function mul(uint a, uint b) internal pure returns (uint c) {
        c = a * b;
        require(a == 0 || c / a == b);
    }
    function div(uint a, uint b) internal pure returns (uint c) {
        require(b > 0);
        c = a / b;
    }
}


// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function transfer(address to, uint tokens) public returns (bool success);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}


contract TokenBank {
    using SafeMath for uint;

    mapping(address => mapping(address => uint)) public balances;

    event TokensDeposited(address depositor, address tokenAddress, uint tokens, uint balanceAfter);
    event TokensWithdrawn(address withdrawer, address tokenAddress, uint tokens, uint balanceAfter);

    function depositTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        require(ERC20Interface(tokenAddress).transferFrom(msg.sender, this, tokens));
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].add(tokens);
        emit TokensDeposited(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function withdrawTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        require(balances[tokenAddress][msg.sender] >= tokens);
        require(ERC20Interface(tokenAddress).transfer(msg.sender, tokens));
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].sub(tokens);
        emit TokensWithdrawn(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function balanceOf(address tokenAddress, address tokenOwner) public view returns (uint tokens) {
        return balances[tokenAddress][tokenOwner];
    }
}
```

<br />

```javascript
var tokenbank24Contract = web3.eth.contract([{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"}]);
var tokenbank24 = tokenbank24Contract.new(
   {
     from: web3.eth.accounts[1], 
     data: '0x608060405234801561001057600080fd5b506104a0806100206000396000f3006080604052600436106100615763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166306b091f9811461006657806366168bd71461008c578063c23f001f146100b0578063f7888aec146100e9575b600080fd5b34801561007257600080fd5b5061008a600160a060020a0360043516602435610110565b005b34801561009857600080fd5b5061008a600160a060020a03600435166024356102a1565b3480156100bc57600080fd5b506100d7600160a060020a036004358116906024351661040a565b60408051918252519081900360200190f35b3480156100f557600080fd5b506100d7600160a060020a0360043581169060243516610424565b600160a060020a0382161580159061012757508015155b151561013257600080fd5b600160a060020a03821660009081526020818152604080832033845290915290205481111561016057600080fd5b604080517fa9059cbb000000000000000000000000000000000000000000000000000000008152336004820152602481018390529051600160a060020a0384169163a9059cbb9160448083019260209291908290030181600087803b1580156101c857600080fd5b505af11580156101dc573d6000803e3d6000fd5b505050506040513d60208110156101f257600080fd5b505115156101ff57600080fd5b600160a060020a038216600090815260208181526040808320338452909152902054610231908263ffffffff61044f16565b600160a060020a03831660008181526020818152604080832033808552908352928190208590558051928352908201929092528082018490526060810192909252517f6b83b455c317523498e4e86849438d4356ad79ba6b355a5e6d5bc05eca6c780f9181900360800190a15050565b600160a060020a038216158015906102b857508015155b15156102c357600080fd5b604080517f23b872dd000000000000000000000000000000000000000000000000000000008152336004820152306024820152604481018390529051600160a060020a038416916323b872dd9160648083019260209291908290030181600087803b15801561033157600080fd5b505af1158015610345573d6000803e3d6000fd5b505050506040513d602081101561035b57600080fd5b5051151561036857600080fd5b600160a060020a03821660009081526020818152604080832033845290915290205461039a908263ffffffff61046416565b600160a060020a03831660008181526020818152604080832033808552908352928190208590558051928352908201929092528082018490526060810192909252517f9d572f819ae4f4b4839dda54bcb4cc8d7c2f0a67807db864716b20eafb5153599181900360800190a15050565b600060208181529281526040808220909352908152205481565b600160a060020a03808316600090815260208181526040808320938516835292905220545b92915050565b60008282111561045e57600080fd5b50900390565b8181018281101561044957600080fd00a165627a7a72305820d7000207f8cd2b549d3a1b22e52aca38d80d46130c1bd7b84b9893eba7702b3a0029', 
     gas: '1000000',
     gasPrice: web3.toWei(10, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})

// INFO [06-11|15:06:49] Submitted contract creation              fullhash=0x87e31aa9b53ca281edb8407a100c1bbb04bf5e5fa06fe865b328642852d422ac contract=0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4
// Contract mined! address: 0x599f97afb54ee5430e1885bbc0b8eb8107f53fd4 transactionHash: 0x87e31aa9b53ca281edb8407a100c1bbb04bf5e5fa06fe865b328642852d422ac
```

Deployed to https://ropsten.etherscan.io/address/0x599F97AFB54ee5430E1885BBc0B8eB8107f53FD4#code

<hr />

<br />

## TokenBank For Solidity 0.4.24 With Checks

Buggy or malicious token contracts can prevent a smart contracts deposit tokens and withdraw tokens functionality from working correctly:

* In the Bad token, both `transfer(...)` and `transferFrom(...)` functions do not throw an error if there is insufficient balance to transfer, and always return *true*.
* In the Partially Bad token, `transfer(...)` does not return a status and does not throw an error. `transferFrom(...)` will always return true.
* From [ERC20](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md), if the transfer is successful, both `transfer(...)` and `transferFrom(...)` should return true. Otherwise these functions should throw an error, or return false.

The following code is an improvement on the previous TokenBank smart contract by adding checks to protect against these buggy or malicious token contracts. 

```javascript
pragma solidity 0.4.24;

// ----------------------------------------------------------------------------
// TokenBank 0.4.24 - To demonstrate deposit and withdrawal of tokens
// with additional checks to confirm that the token transfers have taken place
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Safe maths
// ----------------------------------------------------------------------------
library SafeMath {
    function add(uint a, uint b) internal pure returns (uint c) {
        c = a + b;
        require(c >= a);
    }
    function sub(uint a, uint b) internal pure returns (uint c) {
        require(b <= a);
        c = a - b;
    }
    function mul(uint a, uint b) internal pure returns (uint c) {
        c = a * b;
        require(a == 0 || c / a == b);
    }
    function div(uint a, uint b) internal pure returns (uint c) {
        require(b > 0);
        c = a / b;
    }
}


// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function transfer(address to, uint tokens) public returns (bool success);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}


// ----------------------------------------------------------------------------
// Owned contract
// ----------------------------------------------------------------------------
contract Owned {
    address public owner;
    address public newOwner;

    event OwnershipTransferred(address indexed _from, address indexed _to);

    constructor() public {
        owner = msg.sender;
    }

    modifier onlyOwner {
        require(msg.sender == owner);
        _;
    }

    function transferOwnership(address _newOwner) public onlyOwner {
        newOwner = _newOwner;
    }
    function acceptOwnership() public {
        require(msg.sender == newOwner);
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
        newOwner = address(0);
    }
}


// ----------------------------------------------------------------------------
// TokenBank with checks to protect against buggy or malicious token contracts
// ----------------------------------------------------------------------------
contract TokenBankWithCheck is Owned {
    using SafeMath for uint;

    mapping(address => mapping(address => uint)) public balances;
    mapping(address => bool) enableImpairedTokenContracts;

    event TokensDeposited(address depositor, address tokenAddress, uint tokens, uint balanceAfter);
    event TokensWithdrawn(address withdrawer, address tokenAddress, uint tokens, uint balanceAfter);

    function enableImpairedTokenContract(address tokenAddress, bool enabled) public onlyOwner {
        enableImpairedTokenContracts[tokenAddress] = enabled;
    }

    function depositTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        uint balanceBefore = ERC20Interface(tokenAddress).balanceOf(address(this));
        require(ERC20Interface(tokenAddress).transferFrom(msg.sender, this, tokens) || enableImpairedTokenContracts[tokenAddress]);
        uint balanceAfter = ERC20Interface(tokenAddress).balanceOf(address(this));
        require(balanceBefore.add(tokens) == balanceAfter);
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].add(tokens);
        emit TokensDeposited(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function withdrawTokens(address tokenAddress, uint tokens) public {
        require(tokenAddress != 0 && tokens != 0);
        require(balances[tokenAddress][msg.sender] >= tokens);
        uint balanceBefore = ERC20Interface(tokenAddress).balanceOf(address(this));
        require(ERC20Interface(tokenAddress).transfer(msg.sender, tokens) || enableImpairedTokenContracts[tokenAddress]);
        uint balanceAfter = ERC20Interface(tokenAddress).balanceOf(address(this));
        require(balanceAfter.add(tokens) == balanceBefore);
        balances[tokenAddress][msg.sender] = balances[tokenAddress][msg.sender].sub(tokens);
        emit TokensWithdrawn(msg.sender, tokenAddress, tokens, balances[tokenAddress][msg.sender]);
    }

    function balanceOf(address tokenAddress, address tokenOwner) public view returns (uint tokens) {
        return balances[tokenAddress][tokenOwner];
    }
}
```

<br />

```javascript
var tokenbankwithcheckContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"withdrawTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"depositTokens","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"balances","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"tokens","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"enabled","type":"bool"}],"name":"enableImpairedTokenContract","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"depositor","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensDeposited","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"withdrawer","type":"address"},{"indexed":false,"name":"tokenAddress","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"},{"indexed":false,"name":"balanceAfter","type":"uint256"}],"name":"TokensWithdrawn","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]);
var tokenbankwithcheck = tokenbankwithcheckContract.new(
   {
     from: web3.eth.accounts[1],
     data: '0x608060405260008054600160a060020a03191633179055610924806100256000396000f3006080604052600436106100985763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166306b091f9811461009d57806366168bd7146100c357806379ba5097146100e75780638da5cb5b146100fc578063c23f001f1461012d578063d4ee1d9014610166578063f2fde38b1461017b578063f7888aec1461019c578063fd89a9b5146101c3575b600080fd5b3480156100a957600080fd5b506100c1600160a060020a03600435166024356101e9565b005b3480156100cf57600080fd5b506100c1600160a060020a03600435166024356104b7565b3480156100f357600080fd5b506100c161075b565b34801561010857600080fd5b506101116107e3565b60408051600160a060020a039092168252519081900360200190f35b34801561013957600080fd5b50610154600160a060020a03600435811690602435166107f2565b60408051918252519081900360200190f35b34801561017257600080fd5b5061011161080f565b34801561018757600080fd5b506100c1600160a060020a036004351661081e565b3480156101a857600080fd5b50610154600160a060020a0360043581169060243516610864565b3480156101cf57600080fd5b506100c1600160a060020a03600435166024351515610891565b600080600160a060020a0384161580159061020357508215155b151561020e57600080fd5b600160a060020a038416600090815260026020908152604080832033845290915290205483111561023e57600080fd5b6040805160e060020a6370a082310281523060048201529051600160a060020a038616916370a082319160248083019260209291908290030181600087803b15801561028957600080fd5b505af115801561029d573d6000803e3d6000fd5b505050506040513d60208110156102b357600080fd5b5051604080517fa9059cbb000000000000000000000000000000000000000000000000000000008152336004820152602481018690529051919350600160a060020a0386169163a9059cbb916044808201926020929091908290030181600087803b15801561032157600080fd5b505af1158015610335573d6000803e3d6000fd5b505050506040513d602081101561034b57600080fd5b5051806103705750600160a060020a03841660009081526003602052604090205460ff165b151561037b57600080fd5b6040805160e060020a6370a082310281523060048201529051600160a060020a038616916370a082319160248083019260209291908290030181600087803b1580156103c657600080fd5b505af11580156103da573d6000803e3d6000fd5b505050506040513d60208110156103f057600080fd5b5051905081610405828563ffffffff6108d316565b1461040f57600080fd5b600160a060020a0384166000908152600260209081526040808320338452909152902054610443908463ffffffff6108e316565b600160a060020a038516600081815260026020908152604080832033808552908352928190208590558051928352908201929092528082018690526060810192909252517f6b83b455c317523498e4e86849438d4356ad79ba6b355a5e6d5bc05eca6c780f9181900360800190a150505050565b600080600160a060020a038416158015906104d157508215155b15156104dc57600080fd5b6040805160e060020a6370a082310281523060048201529051600160a060020a038616916370a082319160248083019260209291908290030181600087803b15801561052757600080fd5b505af115801561053b573d6000803e3d6000fd5b505050506040513d602081101561055157600080fd5b5051604080517f23b872dd000000000000000000000000000000000000000000000000000000008152336004820152306024820152604481018690529051919350600160a060020a038616916323b872dd916064808201926020929091908290030181600087803b1580156105c557600080fd5b505af11580156105d9573d6000803e3d6000fd5b505050506040513d60208110156105ef57600080fd5b5051806106145750600160a060020a03841660009081526003602052604090205460ff165b151561061f57600080fd5b6040805160e060020a6370a082310281523060048201529051600160a060020a038616916370a082319160248083019260209291908290030181600087803b15801561066a57600080fd5b505af115801561067e573d6000803e3d6000fd5b505050506040513d602081101561069457600080fd5b50519050806106a9838563ffffffff6108d316565b146106b357600080fd5b600160a060020a03841660009081526002602090815260408083203384529091529020546106e7908463ffffffff6108d316565b600160a060020a038516600081815260026020908152604080832033808552908352928190208590558051928352908201929092528082018690526060810192909252517f9d572f819ae4f4b4839dda54bcb4cc8d7c2f0a67807db864716b20eafb5153599181900360800190a150505050565b600154600160a060020a0316331461077257600080fd5b60015460008054604051600160a060020a0393841693909116917f8be0079c531659141344cd1fd0a4f28419497f9722a3daafe3b4186f6b6457e091a3600180546000805473ffffffffffffffffffffffffffffffffffffffff19908116600160a060020a03841617909155169055565b600054600160a060020a031681565b600260209081526000928352604080842090915290825290205481565b600154600160a060020a031681565b600054600160a060020a0316331461083557600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b600160a060020a038083166000908152600260209081526040808320938516835292905220545b92915050565b600054600160a060020a031633146108a857600080fd5b600160a060020a03919091166000908152600360205260409020805460ff1916911515919091179055565b8181018281101561088b57600080fd5b6000828211156108f257600080fd5b509003905600a165627a7a72305820c2173d15f6b9db6eeed075c4384b8c4178414cf07d1b2422a82cb4b2e30937860029',
     gas: '2000000',
     gasPrice: web3.toWei(10, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})

// INFO [06-15|15:08:29] Submitted contract creation              fullhash=0xb02d82c5860d01e23dbd56f9bcc22602d7597ab524fc934cbd3c3b66e8531722 contract=0xc088B2945129B223abfE2642bD8f0c9B79053a9D

```

https://ropsten.etherscan.io/address/0xc088b2945129b223abfe2642bd8f0c9b79053a9d#code

Note that the BAD (0x765CE7065813aaD399D5d2576f19Aae9d53eBBec) and PBAD (0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56) token contracts addresses have been enabled by calling `enableImpairedTokenContract(...)`, in [0x9523c6ff](https://ropsten.etherscan.io/tx/0x9523c6ffa91f609f9917b44a5a3fca901eb9d0a86438e40cba40d70151b1020d) and [0x449aafc9](https://ropsten.etherscan.io/tx/0x449aafc97e326f33bc3211e5202bd707b685b80de9cd0d9af3fd9b22cd0bb895) respectively.

<br />

<hr />

## Good Token

```javascript
pragma solidity ^0.4.24;

// ----------------------------------------------------------------------------
// GoodToken
//
// Call `drip()` to get 1,000 tokens transferred to your account
//
// Symbol      : GOOD
// Name        : Good
// Total supply: 100,000,000.000000000000000000
// Decimals    : 18
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Safe maths
// ----------------------------------------------------------------------------
library SafeMath {
    function add(uint a, uint b) internal pure returns (uint c) {
        c = a + b;
        require(c >= a);
    }
    function sub(uint a, uint b) internal pure returns (uint c) {
        require(b <= a);
        c = a - b;
    }
    function mul(uint a, uint b) internal pure returns (uint c) {
        c = a * b;
        require(a == 0 || c / a == b);
    }
    function div(uint a, uint b) internal pure returns (uint c) {
        require(b > 0);
        c = a / b;
    }
}


// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function transfer(address to, uint tokens) public returns (bool success);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}


// ----------------------------------------------------------------------------
// Contract function to receive approval and execute function in one call
//
// Borrowed from MiniMeToken
// ----------------------------------------------------------------------------
contract ApproveAndCallFallBack {
    function receiveApproval(address from, uint256 tokens, address token, bytes data) public;
}


// ----------------------------------------------------------------------------
// Owned contract
// ----------------------------------------------------------------------------
contract Owned {
    address public owner;
    address public newOwner;

    event OwnershipTransferred(address indexed _from, address indexed _to);

    constructor() public {
        owner = msg.sender;
    }

    modifier onlyOwner {
        require(msg.sender == owner);
        _;
    }

    function transferOwnership(address _newOwner) public onlyOwner {
        newOwner = _newOwner;
    }
    function acceptOwnership() public {
        require(msg.sender == newOwner);
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
        newOwner = address(0);
    }
}


// ----------------------------------------------------------------------------
// ERC20 Token, with the addition of symbol, name, decimals, a
// fixed supply and a faucet dripper
// ----------------------------------------------------------------------------
contract GoodToken is ERC20Interface, Owned {
    using SafeMath for uint;

    string public symbol = "GOOD";
    string public  name = "Good";
    uint8 public constant decimals = 18;
    uint constant _totalSupply = 100000000 * 10**uint(decimals);

    uint public constant DRIP_AMOUNT = 1000 * 10**uint(decimals);

    mapping(address => uint) balances;
    mapping(address => mapping(address => uint)) allowed;


    // ------------------------------------------------------------------------
    // Constructor
    // ------------------------------------------------------------------------
    constructor() public {
        balances[owner] = _totalSupply;
        emit Transfer(address(0), owner, _totalSupply);
    }


    // ------------------------------------------------------------------------
    // Drip from faucet
    // ------------------------------------------------------------------------
    function drip() public {
        balances[owner] = balances[owner].sub(DRIP_AMOUNT);
        balances[msg.sender] = balances[msg.sender].add(DRIP_AMOUNT);
        emit Transfer(owner, msg.sender, DRIP_AMOUNT);
    }


    // ------------------------------------------------------------------------
    // Total supply
    // ------------------------------------------------------------------------
    function totalSupply() public view returns (uint) {
        return _totalSupply.sub(balances[address(0)]);
    }


    // ------------------------------------------------------------------------
    // Get the token balance for account `tokenOwner`
    // ------------------------------------------------------------------------
    function balanceOf(address tokenOwner) public view returns (uint balance) {
        return balances[tokenOwner];
    }


    // ------------------------------------------------------------------------
    // Transfer the balance from token owner's account to `to` account
    // - Owner's account must have sufficient balance to transfer
    // - 0 value transfers are allowed
    // ------------------------------------------------------------------------
    function transfer(address to, uint tokens) public returns (bool success) {
        balances[msg.sender] = balances[msg.sender].sub(tokens);
        balances[to] = balances[to].add(tokens);
        emit Transfer(msg.sender, to, tokens);
        return true;
    }


    // ------------------------------------------------------------------------
    // Token owner can approve for `spender` to transferFrom(...) `tokens`
    // from the token owner's account
    //
    // https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
    // recommends that there are no checks for the approval double-spend attack
    // as this should be implemented in user interfaces 
    // ------------------------------------------------------------------------
    function approve(address spender, uint tokens) public returns (bool success) {
        allowed[msg.sender][spender] = tokens;
        emit Approval(msg.sender, spender, tokens);
        return true;
    }


    // ------------------------------------------------------------------------
    // Transfer `tokens` from the `from` account to the `to` account
    // 
    // The calling account must already have sufficient tokens approve(...)-d
    // for spending from the `from` account and
    // - From account must have sufficient balance to transfer
    // - Spender must have sufficient allowance to transfer
    // - 0 value transfers are allowed
    // ------------------------------------------------------------------------
    function transferFrom(address from, address to, uint tokens) public returns (bool success) {
        balances[from] = balances[from].sub(tokens);
        allowed[from][msg.sender] = allowed[from][msg.sender].sub(tokens);
        balances[to] = balances[to].add(tokens);
        emit Transfer(from, to, tokens);
        return true;
    }


    // ------------------------------------------------------------------------
    // Returns the amount of tokens approved by the owner that can be
    // transferred to the spender's account
    // ------------------------------------------------------------------------
    function allowance(address tokenOwner, address spender) public view returns (uint remaining) {
        return allowed[tokenOwner][spender];
    }


    // ------------------------------------------------------------------------
    // Token owner can approve for `spender` to transferFrom(...) `tokens`
    // from the token owner's account. The `spender` contract function
    // `receiveApproval(...)` is then executed
    // ------------------------------------------------------------------------
    function approveAndCall(address spender, uint tokens, bytes data) public returns (bool success) {
        allowed[msg.sender][spender] = tokens;
        emit Approval(msg.sender, spender, tokens);
        ApproveAndCallFallBack(spender).receiveApproval(msg.sender, tokens, this, data);
        return true;
    }


    // ------------------------------------------------------------------------
    // Don't accept ETH
    // ------------------------------------------------------------------------
    function () public payable {
        revert();
    }


    // ------------------------------------------------------------------------
    // Owner can transfer out any accidentally sent ERC20 tokens
    // ------------------------------------------------------------------------
    function transferAnyERC20Token(address tokenAddress, uint tokens) public onlyOwner returns (bool success) {
        return ERC20Interface(tokenAddress).transfer(owner, tokens);
    }
}
```

```javascript
var goodtokenContract = web3.eth.contract([{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"},{"name":"data","type":"bytes"}],"name":"approveAndCall","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"tokenAddress","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferAnyERC20Token","outputs":[{"name":"success","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"}]);
var goodtoken = goodtokenContract.new(
   {
     from: web3.eth.accounts[1], 
     data: '0x60c0604052600460808190527f474f4f440000000000000000000000000000000000000000000000000000000060a090815261003e916002919061010a565b506040805180820190915260048082527f476f6f640000000000000000000000000000000000000000000000000000000060209092019182526100839160039161010a565b5034801561009057600080fd5b5060008054600160a060020a0319163317808255600160a060020a0390811682526004602090815260408084206a52b7d2dcc80cd2e4000000908190558454825191825291519190931693927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92908290030190a36101a5565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061014b57805160ff1916838001178555610178565b82800160010185558215610178579182015b8281111561017857825182559160200191906001019061015d565b50610184929150610188565b5090565b6101a291905b80821115610184576000815560010161018e565b90565b610bbf806101b46000396000f3006080604052600436106100f05763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166306fdde0381146100f5578063095ea7b31461017f57806318160ddd146101b757806323b872dd146101de578063313ce5671461020857806370a082311461023357806379ba5097146102545780638da5cb5b1461026b57806395d89b411461029c5780639f678cca146102b1578063a9059cbb146102c6578063cae9ca51146102ea578063d4ee1d9014610353578063dc39d06d14610368578063dd62ed3e1461038c578063e98890a7146103b3578063f2fde38b146103c8575b600080fd5b34801561010157600080fd5b5061010a6103e9565b6040805160208082528351818301528351919283929083019185019080838360005b8381101561014457818101518382015260200161012c565b50505050905090810190601f1680156101715780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b34801561018b57600080fd5b506101a3600160a060020a0360043516602435610477565b604080519115158252519081900360200190f35b3480156101c357600080fd5b506101cc6104de565b60408051918252519081900360200190f35b3480156101ea57600080fd5b506101a3600160a060020a036004358116906024351660443561052b565b34801561021457600080fd5b5061021d610636565b6040805160ff9092168252519081900360200190f35b34801561023f57600080fd5b506101cc600160a060020a036004351661063b565b34801561026057600080fd5b50610269610656565b005b34801561027757600080fd5b506102806106de565b60408051600160a060020a039092168252519081900360200190f35b3480156102a857600080fd5b5061010a6106ed565b3480156102bd57600080fd5b50610269610745565b3480156102d257600080fd5b506101a3600160a060020a0360043516602435610815565b3480156102f657600080fd5b50604080516020600460443581810135601f81018490048402850184019095528484526101a3948235600160a060020a03169460248035953695946064949201919081908401838280828437509497506108c59650505050505050565b34801561035f57600080fd5b50610280610a26565b34801561037457600080fd5b506101a3600160a060020a0360043516602435610a35565b34801561039857600080fd5b506101cc600160a060020a0360043581169060243516610af0565b3480156103bf57600080fd5b506101cc610b1b565b3480156103d457600080fd5b50610269600160a060020a0360043516610b28565b6003805460408051602060026001851615610100026000190190941693909304601f8101849004840282018401909252818152929183018282801561046f5780601f106104445761010080835404028352916020019161046f565b820191906000526020600020905b81548152906001019060200180831161045257829003601f168201915b505050505081565b336000818152600560209081526040808320600160a060020a038716808552908352818420869055815186815291519394909390927f8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925928290030190a35060015b92915050565b600080805260046020527f17ef568e3e12ab5b9c7254a8d58478811de00f9e6eb34345acd53bf8fd09d3ec54610526906a52b7d2dcc80cd2e40000009063ffffffff610b6e16565b905090565b600160a060020a038316600090815260046020526040812054610554908363ffffffff610b6e16565b600160a060020a0385166000908152600460209081526040808320939093556005815282822033835290522054610591908363ffffffff610b6e16565b600160a060020a0380861660009081526005602090815260408083203384528252808320949094559186168152600490915220546105d5908363ffffffff610b8316565b600160a060020a0380851660008181526004602090815260409182902094909455805186815290519193928816927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92918290030190a35060019392505050565b601281565b600160a060020a031660009081526004602052604090205490565b600154600160a060020a0316331461066d57600080fd5b60015460008054604051600160a060020a0393841693909116917f8be0079c531659141344cd1fd0a4f28419497f9722a3daafe3b4186f6b6457e091a3600180546000805473ffffffffffffffffffffffffffffffffffffffff19908116600160a060020a03841617909155169055565b600054600160a060020a031681565b6002805460408051602060018416156101000260001901909316849004601f8101849004840282018401909252818152929183018282801561046f5780601f106104445761010080835404028352916020019161046f565b60008054600160a060020a031681526004602052604090205461077790683635c9adc5dea0000063ffffffff610b6e16565b60008054600160a060020a03168152600460205260408082209290925533815220546107b290683635c9adc5dea0000063ffffffff610b8316565b3360008181526004602090815260408083209490945590548351683635c9adc5dea00000815293519293600160a060020a03909116927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef929181900390910190a3565b33600090815260046020526040812054610835908363ffffffff610b6e16565b3360009081526004602052604080822092909255600160a060020a03851681522054610867908363ffffffff610b8316565b600160a060020a0384166000818152600460209081526040918290209390935580518581529051919233927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef9281900390910190a350600192915050565b336000818152600560209081526040808320600160a060020a038816808552908352818420879055815187815291519394909390927f8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925928290030190a36040517f8f4ffcb10000000000000000000000000000000000000000000000000000000081523360048201818152602483018690523060448401819052608060648501908152865160848601528651600160a060020a038a1695638f4ffcb195948a94938a939192909160a490910190602085019080838360005b838110156109b557818101518382015260200161099d565b50505050905090810190601f1680156109e25780820380516001836020036101000a031916815260200191505b5095505050505050600060405180830381600087803b158015610a0457600080fd5b505af1158015610a18573d6000803e3d6000fd5b506001979650505050505050565b600154600160a060020a031681565b60008054600160a060020a03163314610a4d57600080fd5b60008054604080517fa9059cbb000000000000000000000000000000000000000000000000000000008152600160a060020a0392831660048201526024810186905290519186169263a9059cbb926044808401936020939083900390910190829087803b158015610abd57600080fd5b505af1158015610ad1573d6000803e3d6000fd5b505050506040513d6020811015610ae757600080fd5b50519392505050565b600160a060020a03918216600090815260056020908152604080832093909416825291909152205490565b683635c9adc5dea0000081565b600054600160a060020a03163314610b3f57600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b600082821115610b7d57600080fd5b50900390565b818101828110156104d857600080fd00a165627a7a72305820b5a21f86ac3bda118e10469b8d818e44e46cdb64350a95bcd252360bc285ebb60029', 
     gas: '2000000',
     gasPrice: web3.toWei(6, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})

// INFO [06-11|15:23:39] Submitted contract creation              fullhash=0x9baa7be0484ec167c406222eeb733002ac684d8c41966e9b9b3ed409289bb575 contract=0xd33428f2ABDf06c75e7e51787978420EEb8D2f46
// Contract mined! address: 0xd33428f2abdf06c75e7e51787978420eeb8d2f46 transactionHash: 0x9baa7be0484ec167c406222eeb733002ac684d8c41966e9b9b3ed409289bb575
```

https://ropsten.etherscan.io/address/0xd33428f2ABDf06c75e7e51787978420EEb8D2f46#code

<br />

<hr />

## Bad Token

```javascript
pragma solidity ^0.4.24;

// ----------------------------------------------------------------------------
// BadToken
// - `transfer(...)`, `approve(...)` and `transferFrom(...)` do not return true
// - No SafeMath, checks are in place, but no return status
//
// Call `drip()` to get 1,000 tokens transferred to your account
//
// Symbol      : BAD
// Name        : Bad
// Total supply: 100,000,000.000000000000000000
// Decimals    : 18
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Owned contract
// ----------------------------------------------------------------------------
contract Owned {
    address public owner;
    address public newOwner;

    event OwnershipTransferred(address indexed _from, address indexed _to);

    constructor() public {
        owner = msg.sender;
    }

    modifier onlyOwner {
        require(msg.sender == owner);
        _;
    }

    function transferOwnership(address _newOwner) public onlyOwner {
        newOwner = _newOwner;
    }
    function acceptOwnership() public {
        require(msg.sender == newOwner);
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
        newOwner = address(0);
    }
}


// ----------------------------------------------------------------------------
// Bad ERC20 Token, with the addition of symbol, name, decimals, a
// fixed supply and a faucet dripper
// ----------------------------------------------------------------------------
contract BadToken is Owned {

    string public symbol = "BAD";
    string public  name = "Bad";
    uint8 public constant decimals = 18;
    uint constant _totalSupply = 100000000 * 10**uint(decimals);

    uint public constant DRIP_AMOUNT = 1000 * 10**uint(decimals);

    mapping(address => uint) balances;
    mapping(address => mapping(address => uint)) allowed;

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);

    // ------------------------------------------------------------------------
    // Constructor
    // ------------------------------------------------------------------------
    constructor() public {
        balances[owner] = _totalSupply;
        emit Transfer(address(0), owner, _totalSupply);
    }


    // ------------------------------------------------------------------------
    // Drip from faucet
    // ------------------------------------------------------------------------
    function drip() public {
        if (balances[owner] >= DRIP_AMOUNT) {
            balances[owner] = balances[owner] - DRIP_AMOUNT;
            balances[msg.sender] = balances[msg.sender] + DRIP_AMOUNT;
            emit Transfer(owner, msg.sender, DRIP_AMOUNT);
        }
    }


    // ------------------------------------------------------------------------
    // Total supply
    // ------------------------------------------------------------------------
    function totalSupply() public view returns (uint) {
        return _totalSupply - balances[address(0)];
    }


    // ------------------------------------------------------------------------
    // Get the token balance for account `tokenOwner`
    // ------------------------------------------------------------------------
    function balanceOf(address tokenOwner) public view returns (uint balance) {
        return balances[tokenOwner];
    }


    // ------------------------------------------------------------------------
    // Transfer the balance from token owner's account to `to` account
    // - Owner's account must have sufficient balance to transfer
    // - 0 value transfers are allowed
    //
    // NOTE - No `true` return status
    // ------------------------------------------------------------------------
    function transfer(address to, uint tokens) public {
        if (balances[msg.sender] >= tokens) {
            balances[msg.sender] = balances[msg.sender] - tokens;
            balances[to] = balances[to] + tokens;
            emit Transfer(msg.sender, to, tokens);
        }
    }


    // ------------------------------------------------------------------------
    // Token owner can approve for `spender` to transferFrom(...) `tokens`
    // from the token owner's account
    //
    // https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
    // recommends that there are no checks for the approval double-spend attack
    // as this should be implemented in user interfaces
    //
    // NOTE - No `true` return status
    // ------------------------------------------------------------------------
    function approve(address spender, uint tokens) public {
        allowed[msg.sender][spender] = tokens;
        emit Approval(msg.sender, spender, tokens);
    }


    // ------------------------------------------------------------------------
    // Transfer `tokens` from the `from` account to the `to` account
    // 
    // The calling account must already have sufficient tokens approve(...)-d
    // for spending from the `from` account and
    // - From account must have sufficient balance to transfer
    // - Spender must have sufficient allowance to transfer
    // - 0 value transfers are allowed
    //
    // NOTE - No `true` return status
    // ------------------------------------------------------------------------
    function transferFrom(address from, address to, uint tokens) public {
        if (balances[from] >= tokens && allowed[from][msg.sender] >= tokens) {
            balances[from] = balances[from] - tokens;
            allowed[from][msg.sender] = allowed[from][msg.sender] - tokens;
            balances[to] = balances[to] + tokens;
            emit Transfer(from, to, tokens);
        }
    }


    // ------------------------------------------------------------------------
    // Returns the amount of tokens approved by the owner that can be
    // transferred to the spender's account
    // ------------------------------------------------------------------------
    function allowance(address tokenOwner, address spender) public view returns (uint remaining) {
        return allowed[tokenOwner][spender];
    }


    // ------------------------------------------------------------------------
    // Don't accept ETH
    // ------------------------------------------------------------------------
    function () public payable {
        revert();
    }
}
```

```javascript
var badtokenContract = web3.eth.contract([{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]);
var badtoken = badtokenContract.new(
   {
     from: web3.eth.accounts[1], 
     data: '0x60c0604052600360808190527f424144000000000000000000000000000000000000000000000000000000000060a090815261003e9160029190610108565b506040805180820190915260038082527f426164000000000000000000000000000000000000000000000000000000000060209092019182526100819181610108565b5034801561008e57600080fd5b5060008054600160a060020a0319163317808255600160a060020a0390811682526004602090815260408084206a52b7d2dcc80cd2e4000000908190558454825191825291519190931693927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92908290030190a36101a3565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061014957805160ff1916838001178555610176565b82800160010185558215610176579182015b8281111561017657825182559160200191906001019061015b565b50610182929150610186565b5090565b6101a091905b80821115610182576000815560010161018c565b90565b610825806101b26000396000f3006080604052600436106100da5763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166306fdde0381146100df578063095ea7b31461016957806318160ddd1461018f57806323b872dd146101b6578063313ce567146101e057806370a082311461020b57806379ba50971461022c5780638da5cb5b1461024157806395d89b41146102725780639f678cca14610287578063a9059cbb1461029c578063d4ee1d90146102c0578063dd62ed3e146102d5578063e98890a7146102fc578063f2fde38b14610311575b600080fd5b3480156100eb57600080fd5b506100f4610332565b6040805160208082528351818301528351919283929083019185019080838360005b8381101561012e578181015183820152602001610116565b50505050905090810190601f16801561015b5780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b34801561017557600080fd5b5061018d600160a060020a03600435166024356103c0565b005b34801561019b57600080fd5b506101a4610422565b60408051918252519081900360200190f35b3480156101c257600080fd5b5061018d600160a060020a036004358116906024351660443561045d565b3480156101ec57600080fd5b506101f5610531565b6040805160ff9092168252519081900360200190f35b34801561021757600080fd5b506101a4600160a060020a0360043516610536565b34801561023857600080fd5b5061018d610551565b34801561024d57600080fd5b506102566105d9565b60408051600160a060020a039092168252519081900360200190f35b34801561027e57600080fd5b506100f46105e8565b34801561029357600080fd5b5061018d610640565b3480156102a857600080fd5b5061018d600160a060020a03600435166024356106ec565b3480156102cc57600080fd5b5061025661076c565b3480156102e157600080fd5b506101a4600160a060020a036004358116906024351661077b565b34801561030857600080fd5b506101a46107a6565b34801561031d57600080fd5b5061018d600160a060020a03600435166107b3565b6003805460408051602060026001851615610100026000190190941693909304601f810184900484028201840190925281815292918301828280156103b85780601f1061038d576101008083540402835291602001916103b8565b820191906000526020600020905b81548152906001019060200180831161039b57829003601f168201915b505050505081565b336000818152600560209081526040808320600160a060020a03871680855290835292819020859055805185815290519293927f8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925929181900390910190a35050565b6000805260046020527f17ef568e3e12ab5b9c7254a8d58478811de00f9e6eb34345acd53bf8fd09d3ec546a52b7d2dcc80cd2e40000000390565b600160a060020a03831660009081526004602052604090205481118015906104a85750600160a060020a03831660009081526005602090815260408083203384529091529020548111155b1561052c57600160a060020a0380841660008181526004602081815260408084208054889003905560058252808420338552825280842080548890039055948716808452918152918490208054860190558351858152935190937fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92908290030190a35b505050565b601281565b600160a060020a031660009081526004602052604090205490565b600154600160a060020a0316331461056857600080fd5b60015460008054604051600160a060020a0393841693909116917f8be0079c531659141344cd1fd0a4f28419497f9722a3daafe3b4186f6b6457e091a3600180546000805473ffffffffffffffffffffffffffffffffffffffff19908116600160a060020a03841617909155169055565b600054600160a060020a031681565b6002805460408051602060018416156101000260001901909316849004601f810184900484028201840190925281815292918301828280156103b85780601f1061038d576101008083540402835291602001916103b8565b60008054600160a060020a0316815260046020526040902054683635c9adc5dea00000116106ea5760008054600160a060020a0390811682526004602090815260408084208054683635c9adc5de9fffff19019055338085528185208054683635c9adc5dea00000908101909155945482519586529151909491909316927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef929181900390910190a35b565b3360009081526004602052604090205481116107685733600081815260046020908152604080832080548690039055600160a060020a03861680845292819020805486019055805185815290519293927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef929181900390910190a35b5050565b600154600160a060020a031681565b600160a060020a03918216600090815260056020908152604080832093909416825291909152205490565b683635c9adc5dea0000081565b600054600160a060020a031633146107ca57600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a03929092169190911790555600a165627a7a72305820c31351384de3742fa08a37362e9fb543ffd83668a4abff46320fb1c52b86bd250029', 
     gas: '2000000',
     gasPrice: web3.toWei(6, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})

// INFO [06-11|15:39:28] Submitted contract creation              fullhash=0xba47ed4ebc9c6d1f3b789ca573ae14d6c824ceaddf9be39eb978797754b04302 contract=0x765CE7065813aaD399D5d2576f19Aae9d53eBBec
// 
```

https://ropsten.etherscan.io/address/0x765CE7065813aaD399D5d2576f19Aae9d53eBBec#code

<br />

<hr />

## Partially Bad Token

```javascript
pragma solidity ^0.4.24;

// ----------------------------------------------------------------------------
// PartiallyBadToken
// - `transfer(...)` and `approve(...)` do not return true
// - `transferFrom(...)` returns true
// - No SafeMath, checks are in place, but no return status
//
// Call `drip()` to get 1,000 tokens transferred to your account
//
// Symbol      : PBAD
// Name        : Partially Bad
// Total supply: 100,000,000.000000000000000000
// Decimals    : 18
//
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Owned contract
// ----------------------------------------------------------------------------
contract Owned {
    address public owner;
    address public newOwner;

    event OwnershipTransferred(address indexed _from, address indexed _to);

    constructor() public {
        owner = msg.sender;
    }

    modifier onlyOwner {
        require(msg.sender == owner);
        _;
    }

    function transferOwnership(address _newOwner) public onlyOwner {
        newOwner = _newOwner;
    }
    function acceptOwnership() public {
        require(msg.sender == newOwner);
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
        newOwner = address(0);
    }
}


// ----------------------------------------------------------------------------
// Bad ERC20 Token, with the addition of symbol, name, decimals, a
// fixed supply and a faucet dripper
// ----------------------------------------------------------------------------
contract PartiallyBadToken is Owned {

    string public symbol = "PBAD";
    string public  name = "Partially Bad";
    uint8 public constant decimals = 18;
    uint constant _totalSupply = 100000000 * 10**uint(decimals);

    uint public constant DRIP_AMOUNT = 1000 * 10**uint(decimals);

    mapping(address => uint) balances;
    mapping(address => mapping(address => uint)) allowed;

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);

    // ------------------------------------------------------------------------
    // Constructor
    // ------------------------------------------------------------------------
    constructor() public {
        balances[owner] = _totalSupply;
        emit Transfer(address(0), owner, _totalSupply);
    }


    // ------------------------------------------------------------------------
    // Drip from faucet
    // ------------------------------------------------------------------------
    function drip() public {
        if (balances[owner] >= DRIP_AMOUNT) {
            balances[owner] = balances[owner] - DRIP_AMOUNT;
            balances[msg.sender] = balances[msg.sender] + DRIP_AMOUNT;
            emit Transfer(owner, msg.sender, DRIP_AMOUNT);
        }
    }


    // ------------------------------------------------------------------------
    // Total supply
    // ------------------------------------------------------------------------
    function totalSupply() public view returns (uint) {
        return _totalSupply - balances[address(0)];
    }


    // ------------------------------------------------------------------------
    // Get the token balance for account `tokenOwner`
    // ------------------------------------------------------------------------
    function balanceOf(address tokenOwner) public view returns (uint balance) {
        return balances[tokenOwner];
    }


    // ------------------------------------------------------------------------
    // Transfer the balance from token owner's account to `to` account
    // - Owner's account must have sufficient balance to transfer
    // - 0 value transfers are allowed
    //
    // NOTE - No `true` return status
    // ------------------------------------------------------------------------
    function transfer(address to, uint tokens) public {
        if (balances[msg.sender] >= tokens) {
            balances[msg.sender] = balances[msg.sender] - tokens;
            balances[to] = balances[to] + tokens;
            emit Transfer(msg.sender, to, tokens);
        }
    }


    // ------------------------------------------------------------------------
    // Token owner can approve for `spender` to transferFrom(...) `tokens`
    // from the token owner's account
    //
    // https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
    // recommends that there are no checks for the approval double-spend attack
    // as this should be implemented in user interfaces
    //
    // NOTE - No `true` return status
    // ------------------------------------------------------------------------
    function approve(address spender, uint tokens) public {
        allowed[msg.sender][spender] = tokens;
        emit Approval(msg.sender, spender, tokens);
    }


    // ------------------------------------------------------------------------
    // Transfer `tokens` from the `from` account to the `to` account
    // 
    // The calling account must already have sufficient tokens approve(...)-d
    // for spending from the `from` account and
    // - From account must have sufficient balance to transfer
    // - Spender must have sufficient allowance to transfer
    // - 0 value transfers are allowed
    // ------------------------------------------------------------------------
    function transferFrom(address from, address to, uint tokens) public returns (bool) {
        if (balances[from] >= tokens && allowed[from][msg.sender] >= tokens) {
            balances[from] = balances[from] - tokens;
            allowed[from][msg.sender] = allowed[from][msg.sender] - tokens;
            balances[to] = balances[to] + tokens;
            emit Transfer(from, to, tokens);
        }
        return true;
    }


    // ------------------------------------------------------------------------
    // Returns the amount of tokens approved by the owner that can be
    // transferred to the spender's account
    // ------------------------------------------------------------------------
    function allowance(address tokenOwner, address spender) public view returns (uint remaining) {
        return allowed[tokenOwner][spender];
    }


    // ------------------------------------------------------------------------
    // Don't accept ETH
    // ------------------------------------------------------------------------
    function () public payable {
        revert();
    }
}
```

```javascript
var partiallybadtokenContract = web3.eth.contract([{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"tokens","type":"uint256"}],"name":"approve","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"acceptOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"drip","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"tokens","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"newOwner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"tokenOwner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"DRIP_AMOUNT","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"tokenOwner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"tokens","type":"uint256"}],"name":"Approval","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"}],"name":"OwnershipTransferred","type":"event"}]);
var partiallybadtoken = partiallybadtokenContract.new(
   {
     from: web3.eth.accounts[1], 
     data: '0x60c0604052600460808190527f504241440000000000000000000000000000000000000000000000000000000060a090815261003e916002919061010a565b5060408051808201909152600d8082527f5061727469616c6c79204261640000000000000000000000000000000000000060209092019182526100839160039161010a565b5034801561009057600080fd5b5060008054600160a060020a0319163317808255600160a060020a0390811682526004602090815260408084206a52b7d2dcc80cd2e4000000908190558454825191825291519190931693927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92908290030190a36101a5565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061014b57805160ff1916838001178555610178565b82800160010185558215610178579182015b8281111561017857825182559160200191906001019061015d565b50610184929150610188565b5090565b6101a291905b80821115610184576000815560010161018e565b90565b61083e806101b46000396000f3006080604052600436106100da5763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166306fdde0381146100df578063095ea7b31461016957806318160ddd1461018f57806323b872dd146101b6578063313ce567146101f457806370a082311461021f57806379ba5097146102405780638da5cb5b1461025557806395d89b41146102865780639f678cca1461029b578063a9059cbb146102b0578063d4ee1d90146102d4578063dd62ed3e146102e9578063e98890a714610310578063f2fde38b14610325575b600080fd5b3480156100eb57600080fd5b506100f4610346565b6040805160208082528351818301528351919283929083019185019080838360005b8381101561012e578181015183820152602001610116565b50505050905090810190601f16801561015b5780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b34801561017557600080fd5b5061018d600160a060020a03600435166024356103d4565b005b34801561019b57600080fd5b506101a4610436565b60408051918252519081900360200190f35b3480156101c257600080fd5b506101e0600160a060020a0360043581169060243516604435610471565b604080519115158252519081900360200190f35b34801561020057600080fd5b5061020961054a565b6040805160ff9092168252519081900360200190f35b34801561022b57600080fd5b506101a4600160a060020a036004351661054f565b34801561024c57600080fd5b5061018d61056a565b34801561026157600080fd5b5061026a6105f2565b60408051600160a060020a039092168252519081900360200190f35b34801561029257600080fd5b506100f4610601565b3480156102a757600080fd5b5061018d610659565b3480156102bc57600080fd5b5061018d600160a060020a0360043516602435610705565b3480156102e057600080fd5b5061026a610785565b3480156102f557600080fd5b506101a4600160a060020a0360043581169060243516610794565b34801561031c57600080fd5b506101a46107bf565b34801561033157600080fd5b5061018d600160a060020a03600435166107cc565b6003805460408051602060026001851615610100026000190190941693909304601f810184900484028201840190925281815292918301828280156103cc5780601f106103a1576101008083540402835291602001916103cc565b820191906000526020600020905b8154815290600101906020018083116103af57829003601f168201915b505050505081565b336000818152600560209081526040808320600160a060020a03871680855290835292819020859055805185815290519293927f8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925929181900390910190a35050565b6000805260046020527f17ef568e3e12ab5b9c7254a8d58478811de00f9e6eb34345acd53bf8fd09d3ec546a52b7d2dcc80cd2e40000000390565b600160a060020a03831660009081526004602052604081205482118015906104bc5750600160a060020a03841660009081526005602090815260408083203384529091529020548211155b1561054057600160a060020a0380851660008181526004602081815260408084208054899003905560058252808420338552825280842080548990039055948816808452918152918490208054870190558351868152935190937fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef92908290030190a35b5060019392505050565b601281565b600160a060020a031660009081526004602052604090205490565b600154600160a060020a0316331461058157600080fd5b60015460008054604051600160a060020a0393841693909116917f8be0079c531659141344cd1fd0a4f28419497f9722a3daafe3b4186f6b6457e091a3600180546000805473ffffffffffffffffffffffffffffffffffffffff19908116600160a060020a03841617909155169055565b600054600160a060020a031681565b6002805460408051602060018416156101000260001901909316849004601f810184900484028201840190925281815292918301828280156103cc5780601f106103a1576101008083540402835291602001916103cc565b60008054600160a060020a0316815260046020526040902054683635c9adc5dea00000116107035760008054600160a060020a0390811682526004602090815260408084208054683635c9adc5de9fffff19019055338085528185208054683635c9adc5dea00000908101909155945482519586529151909491909316927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef929181900390910190a35b565b3360009081526004602052604090205481116107815733600081815260046020908152604080832080548690039055600160a060020a03861680845292819020805486019055805185815290519293927fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef929181900390910190a35b5050565b600154600160a060020a031681565b600160a060020a03918216600090815260056020908152604080832093909416825291909152205490565b683635c9adc5dea0000081565b600054600160a060020a031633146107e357600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a03929092169190911790555600a165627a7a72305820261117856cea9155b3b45d908dfef758921b8bdfcbf7d3c67506dbb345a0e7010029', 
     gas: '2000000',
     gasPrice: web3.toWei(10, "gwei")
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
})
// INFO [06-11|17:53:58] Submitted contract creation              fullhash=0x55dd7b2747aa98207a2dd143c2010580761c89862ed12def56dfe925f63ebcd8 contract=0x5f7790574933FEa2ACd6E8C6a08b1104E1Bc4D56

```

https://ropsten.etherscan.io/address/0x5f7790574933fea2acd6e8c6a08b1104e1bc4d56#code