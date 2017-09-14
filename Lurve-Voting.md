A simple Yes/No voting smart contract. Can be used to display the number of likes and dislikes on your web page.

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

```javascript
pragma solidity ^0.4.15;

contract LurveOption {
    Lurve public lurve;
    uint public yesNo;
    
    function LurveOption(Lurve _lurve, uint _yesNo) {
        lurve = _lurve;
        yesNo = _yesNo;
    }
    
    function () payable {
        lurve.registerLurve(msg.sender, yesNo);
        msg.sender.transfer(msg.value);
    }
}

contract Lurve {
    LurveOption public lurveNo;
    LurveOption public lurveYes;
    
    uint public noCount;
    uint public yesCount;
    
    mapping(address => bool) public seen;
    
    event LurveIt(address indexed addr, uint yesNo);
    
    function Lurve() {
        lurveNo = new LurveOption(this, 0);
        lurveYes = new LurveOption(this, 1);
    }
    
    function registerLurve(address addr, uint yesNo) {
        require(!seen[addr]);
        seen[addr] = true;
        if (yesNo == 0) {
            noCount++;
        } else {
            yesCount++;
        }
        LurveIt(addr, yesNo);
    }
}
```