A simple Yes/No voting smart contract. Can be used to display the number of likes and dislikes on your web page.

The main Lurve contract is deployed to Ropsten at [0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e](https://ropsten.etherscan.io/address/0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e#code) in block [1673487](https://ropsten.etherscan.io/block/1673487).

#### Question - Do you love the Lurve Voting contract?

* Vote **No** by sending a 0 or non-0 Ropsten ETH transaction to the No LurveOption contract at [0x81f1cbd46757fcfb86d00006796d44d419485cae](https://ropsten.etherscan.io/address/0x81f1cbd46757fcfb86d00006796d44d419485cae).

* Vote **Yes** by sending a 0 or non-0 Ropsten ETH transaction to the Yes LurveOption contract at [0x2626f5433eaac1fb6c8b018f1dd2f190afac5ecd](https://ropsten.etherscan.io/address/0x2626f5433eaac1fb6c8b018f1dd2f190afac5ecd).

You can view the results at the main Lurve contract at [0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e](https://ropsten.etherscan.io/address/0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e#readContract).

The Application Binary Interface for the main Lurve contract deployed to Ropsten at [0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e](https://ropsten.etherscan.io/address/0xf6b27a4d625c997eebe8f48765cac6fda74bbf9e#code):

> [{"constant":true,"inputs":[],"name":"yesNo","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"lurve","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_lurve","type":"address"},{"name":"_yesNo","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":true,"stateMutability":"payable","type":"fallback"}]

<br />

## How It Works

The Lurve smart contract will create two addresses.

Users send a transaction to either of the two addresses.

Sending the transaction to the first address will register a vote of **No** and sending the transaction to the second address will register a vote of **Yes**.

Each account can only vote once, either a **No** or **Yes**.

Any ethers sent with the transaction will be returned back to the user's account. Transactions sending 0 ETH are accepted, and preferred.

<br />

## Notes

* The `yesNo` flag is a `uint` so you can extend it to multiple states instead of just a Yes/No. Otherwise it can be replaced by `bool`.

<br />

## Smart Contract

From [Lurve.sol](../blob/master/contracts/Lurve.sol):

```javascript
pragma solidity ^0.4.15;

// -----------------------------------------------------------------------------
// See https://github.com/bokkypoobah/EthVoter
// 
// The MIT Licence 2017
// -----------------------------------------------------------------------------
contract LurveOption {
    Lurve public lurve;
    uint public yesNo;
    
    // Constructor - save parameters
    function LurveOption(Lurve _lurve, uint _yesNo) {
        lurve = _lurve;
        yesNo = _yesNo;
    }
    
    // User sends a 0 or non-0 ETH transaction to the address
    function () payable {
        // Call the factory to register the votes
        lurve.registerLurve(msg.sender, yesNo);
        // Send back any non-0 ETH
        if (msg.value > 0) {
            msg.sender.transfer(msg.value);
        }
    }
}

contract Lurve {
    // Contract addresses
    LurveOption public lurveNo;
    LurveOption public lurveYes;
    
    // Count of No votes
    uint public noCount;
    // Count of Yes votes
    uint public yesCount;
    
    // Save addresses that have voted
    mapping(address => bool) public seen;
    
    event LurveIt(address indexed addr, uint yesNo);
    
    // Constructor - deploy the yes and no contracts
    function Lurve() {
        // Deploy a contract to an address that will register a '0' vote
        lurveNo = new LurveOption(this, 0);
        // Deploy a contract to an address that will register a '1' vote
        lurveYes = new LurveOption(this, 1);
    }
    
    function registerLurve(address addr, uint yesNo) {
        // Only allow each address to vote once
        require(!seen[addr]);
        // Register the address that is voting
        seen[addr] = true;
        // Register the vote
        if (yesNo == 0) {
            noCount++;
        } else {
            yesCount++;
        }
        // Log the event
        LurveIt(addr, yesNo);
    }
}
```