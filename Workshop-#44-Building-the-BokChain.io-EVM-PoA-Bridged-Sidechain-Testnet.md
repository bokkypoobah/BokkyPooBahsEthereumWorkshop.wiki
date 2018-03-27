Status: Working on it

## Summary

Note that this setup is for a test, and is not necessarily secure or robust. 

<br />

<hr />

## Table of Contents

* [Summary](#summary)
* [References](#references)
* [Virtual Server Setup](#virtual-server-setup)
* [Blockchain Node Setup](#blockchain-node-setup)
* [Blockchain Explorer Setup](#blockchain-explorer-setup)
* [Connection To The BokChain.io PoA Network](#connection-to-the-bokchain-poa-network)

<br />

<hr />

## References

* Parity PoA
  * [https://wiki.parity.io/Chain-specification](https://wiki.parity.io/Chain-specification)
  * [https://wiki.parity.io/Proof-of-Authority-Chains.html](https://wiki.parity.io/Proof-of-Authority-Chains.html)
  * [https://wiki.parity.io/Pluggable-Consensus.html#aura](https://wiki.parity.io/Pluggable-Consensus.html#aura)
  * [https://github.com/paritytech/wiki/blob/master/Demo-PoA-tutorial.md](https://github.com/paritytech/wiki/blob/master/Demo-PoA-tutorial.md)
  * [How to enable byzantium on new networks #7124](https://github.com/paritytech/parity/issues/7124)
  * [Txs not mined in PoA chain with validator smart contract #4711](https://github.com/paritytech/parity/issues/4711)
* `geth` PoA
  * [Setup your own private Proof-of-Authority Ethereum network with Geth](https://hackernoon.com/setup-your-own-private-proof-of-authority-ethereum-network-with-geth-9a0a3750cda8)
* Grid+ CryptoBridge Contracts And Clients
  * [https://github.com/GridPlus/cryptobridge-contracts](https://github.com/GridPlus/cryptobridge-contracts)
  * [https://github.com/GridPlus/cryptobridge-client](https://github.com/GridPlus/cryptobridge-client)
  * [Video from ScalingNOW!](https://www.youtube.com/watch?v=ZYVW74Q7DaY)
* Parity Bridge
  * [https://github.com/paritytech/parity-bridge](https://github.com/paritytech/parity-bridge)
  * [Video from ScalingNOW!](https://www.youtube.com/watch?v=yopd0VU3Kjg)
* POA.network
  * [https://poa.network/](https://poa.network/)
  * [https://medium.com/poa-network](https://medium.com/poa-network)
  * [https://github.com/poanetwork/wiki](https://github.com/poanetwork/wiki)
  * [https://github.com/poanetwork/parity-bridge](https://github.com/poanetwork/parity-bridge)
  * [https://github.com/poanetwork/bridge-ui](https://github.com/poanetwork/bridge-ui)
  * [https://github.com/poanetwork/poa-explorer](https://github.com/poanetwork/poa-explorer)
  * [https://github.com/poanetwork/poa-network-consensus-contracts](https://github.com/poanetwork/poa-network-consensus-contracts)
  * [Video from ScalingNOW!](https://www.youtube.com/watch?v=Moh8QG6FFeI)
* General Scaling
  * ScalingNOW! in Barcelona - 05-06 Mar 2018
    * [Detailed Notes](https://docs.google.com/document/d/1AAdN1J1oWxYmlWhOTRPMQ4WLzL-JSUmTyG9vYpyKNk0/edit#heading=h.l09gi24cysag)
    * [Videos](https://www.youtube.com/results?search_query=scalingnow%21)
  * [All videos from EthCC '18 in Paris - 08-10 Mar 2018](https://www.reddit.com/r/ethereum/comments/83mz5q/all_videos_from_ethcc_18_in_paris/)
  * Plasma
    * [Plasma:  Scalable Autonomous Smart Contracts](https://plasma.io/plasma.pdf)
    * [Plasma and the Internet of Money](https://blog.gridplus.io/plasma-and-the-internet-of-money-ccf7d5e8c3be)

<br />

<hr />

## Virtual Server Setup

Create Virtual Server Instance
* Starting out with 4Gb RAM, 48 Gb SSD, 3Tb transfers
* OS Ubuntu 16.04 LTS
  * 4Gb Swap (resize main disk down first)
  * Remainder main disk
* Boot
* Set up user
  ```
  sudo adduser {user}
  sudo usermod -aG sudo {user}
  sudo usermod -aG adm {user}
  ```
* `ssh-copy-id` on client
* Disable root login and disable passwords
  ```
  sudo vi /etc/ssh/sshd_config
    PermitRootLogin no
    PasswordAuthentication no
  sudo service ssh restart
* Associate IP address with DNS (NameCheap DNS server dns1.registrar-servers.com)
* Install webserver
  ```
  sudo apt-get update
  sudo apt-get upgrade
  sudo apt-get install apache2
  ```
* Set up firewall - https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-14-04
  ```
  sudo apt-get install ufw
  sudo ufw reset
  sudo ufw status verbose
    inactive
  sudo ufw default deny incoming
  sudo ufw default allow outgoing
  sudo ufw allow ssh
  sudo ufw allow "Apache Full"
  sudo ufw allow 30303
  sudo ufw enable
  sudo ufw status verbose
  ```
* Configure timezone
  ```
  sudo dpkg-reconfigure tzdata
  ```
* Configure SSL - https://certbot.eff.org/lets-encrypt/ubuntuxenial-apache
  ```
  sudo apt-get install software-properties-common
  sudo add-apt-repository ppa:certbot/certbot
  sudo apt-get update
  sudo apt-get install python-certbot-apache
  sudo certbot --apache
  # Automated renewal check
  more /etc/cron.d/certbot 
  ```
* Tools - [`screen` Quick Reference](http://aperiodic.net/screen/quick_reference#screen_quick_reference)
  ```
  sudo apt-get install screen
  ```

<br />

<hr />

## Blockchain Node Setup

Want to set up Parity with [Aura](https://wiki.parity.io/Aura) consensus algorithm
* Install Parity - https://github.com/paritytech/parity/releases
  ```
  wget http://d1h4xl4cr1h0mo.cloudfront.net/v1.9.5/x86_64-unknown-linux-gnu/parity_1.9.5_ubuntu_amd64.deb
  sudo apt install ./parity_1.9.5_ubuntu_amd64.deb
  which parity
    /usr/bin/parity
  parity --version
    ... Parity/v1.9.5-...
  ```
* Install Parity as a service
  ```
  vi /etc/systemd/system/parity.service
    [Unit]
    Description=Parity
    
    [Service]
    Type=simple
    User={your username}
    Restart=always
    # Update below with desired configuration
    ExecStart=/usr/bin/parity --warp --port 30303 --jsonrpc-port 8545 --no-dapps --no-ui
    
    [Install]
    WantedBy=default.target
  ```
* Parity configuration - https://wiki.parity.io/Configuring-Parity
  ```
  parity --chain /etc/parity/bokchain_specs.json --reserved-peers /etc/parity/bokchain_bootnodes.txt --tracing=on --fat-db=on --pruning=archive --engine-signer={account} --password ~/password.txt --force-sealing
  ```

<br />

### Testing With POA.network

To test using POA.network's blockchain, use the following [spec.json](https://github.com/poanetwork/poa-chain-spec/blob/core/spec.json) and [bootnodes.txt](https://github.com/poanetwork/poa-chain-spec/blob/core/bootnodes.txt) - from [POA Installation](https://github.com/poanetwork/wiki/wiki/POA-Installation). In my setup, I've renamed the files as `poa_specs.json` and `poa_bootnodes.txt`, and installed these files in `/etc/parity`.

* Start the network
  ```
  parity --chain /etc/parity/poa_spec.json --reserved-peers /etc/parity/poa_bootnodes.txt --tracing=on --fat-db=on --pruning=archive
  ```

<br />

<hr />

## Blockchain Explorer Setup

Either from source or using Docker.

<br />

### From Source

Install EtherChain-Light
* Install Node.js and npm - https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04
  ```
  sudo apt-get install nodejs
  sudo apt-get install npm
  # above did not work
  curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
  view nodesource_setup.sh 
  sudo bash nodesource_setup.sh 
  sudo apt-get install nodejs
  sudo apt-get install npm
  sudo apt-get install build-essential
  ```
* Install EtherChain Light - https://github.com/gobitfly/etherchain-light
  ```
  # Append --tracing=on --fat-db=on --pruning=archive to the parity command
  sudo apt install git
  git clone https://github.com/gobitfly/etherchain-light --recursive
  cd etherchain-light
  cp config.js.example config.js
  npm install
  npm install
  npm start
  npm install leveldown
  npm start
  npm install ethereumjs-abi
  # Finally got it to start
  npm start
  ```
  Start as service - https://stackoverflow.com/questions/4018154/how-do-i-run-a-node-js-app-as-a-background-service
* Add port 3000 from firewall
  ```
  sudo ufw allow 3000
  ```

Install Apache Proxy
* Install modules
  ```
  sudo a2enmod proxy
  sudo a2enmod proxy_http
  ```
* Add the following to `/etc/apache2/sites-enabled/000-default-le-ssl.conf`, just before `</VirtualHost>`
  ```
    ProxyPass /explorer http://localhost:3000/
    ProxyPassReverse /explorer http://localhost:3000/
  ```
* Restart Apache
  ```
  sudo systemctl restart apache2
  ```
* Remove port 3000 from firewall
  ```
  sudo ufw deny 3000
  ```

Install Go-Ethereum
* From https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu
  ```
  sudo apt-get install software-properties-common
  sudo add-apt-repository -y ppa:ethereum/ethereum
  sudo apt-get update
  sudo apt-get install ethereum
  which geth
    /usr/bin/geth
  geth attach rpc:http://localhost:8545
  ```

<br />

### Docker
Make sure you started your node with those parameters:
```
parity --tracing=on --fat-db=on --pruning=archive --chain ./bokchain_specs.json --reserved-peers ./bokchain_bootnodes.txt --force-sealing --jsonrpc-interface=all --jsonrpc-hosts=all ui
```
Note: On MacOs it could be in: `/Applications/Parity\ Ethereum.app/Contents/MacOS/parity`

#### MacOS
Start the Etherchain explorer in Docker with this command:

```
docker run -p 3000:3000 radek1st/etherchain-light:macos
```
The explorer should be running on http://localhost:3000

#### Linux (not tested yet)
Start the Etherchain explorer in Docker with this command:
````
docker run -p 3000:3000 --network="host" radek1st/etherchain-light:linux
````
The explorer should be running on http://localhost:3000

<br />

<hr />

## Connection To The BokChain PoA Network

### Bootnodes

Copy the following text and paste it into `bokchain_bootnodes.txt`:
```
enode://eb9f7cc558e58ac4bbc239f0b835dd8e6fa2a975c342a32156d47ad77dedea225af6402a013ecbe31e9ac99973c7ecf832f9e6111febe7f213b320a51d4c0261@192.155.85.249:30303
enode://1bac7aa499bcd98bf84b10190cfe91ab1747abcc0b3b8d7878ce08b967c5e4c2334e0e1a382756601186a6b81be7999496f4ba1905a578df54f3d47dab3c67e7@173.255.223.9:30303
```

<br />

### Specs.json

Copy the following text and paste it into `bokchain_specs.json`:
```javascript
{
  "name": "BokChain",
  "engine": {
    "authorityRound": {
      "params": {
        "stepDuration": "5",
        "blockReward": "0x29a2241af62c0000",
        "validators" : {
          "list": [
            "0xb0b0a70082bac9d9a7539fba5cac22db8abe2369",
            "0xbaba197a32ac03297d30ddbe4a11261fb20aab24",
            "0xbebec58f5c462434b16579fc19d808b8232e41b0"
          ]
        }
      }
    }
  },
  "params": {
    "accountStartNonce": "0x0",
    "gasLimitBoundDivisor": "0x400",
    "maximumExtraDataSize": "0x20",
    "minGasLimit": "0x1388",
    "networkID" : "0xb0b0",
    "eip140Transition": "0x0",
    "eip211Transition": "0x0",
    "eip214Transition": "0x0",
    "eip658Transition": "0x0"
  },
  "genesis": {
    "seal": {
      "authorityRound": {
        "step": "0x0",
        "signature": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
      }
    },
    "difficulty": "0x20000",
    "author": "0xb0b0a70082bac9d9a7539fba5cac22db8abe2369",
    "extraData": "0x426f626f20776173206865726521",
    "timestamp": "1520046183",
    "gasLimit": "0x5B8D80"
  },
  "accounts": {
    "0x0000000000000000000000000000000000000001": { "balance": "1", "builtin": { "name": "ecrecover", "pricing": { "linear": { "base": 3000, "word": 0 } } } },
    "0x0000000000000000000000000000000000000002": { "balance": "1", "builtin": { "name": "sha256", "pricing": { "linear": { "base": 60, "word": 12 } } } },
    "0x0000000000000000000000000000000000000003": { "balance": "1", "builtin": { "name": "ripemd160", "pricing": { "linear": { "base": 600, "word": 120 } } } },
    "0x0000000000000000000000000000000000000004": { "balance": "1", "builtin": { "name": "identity", "pricing": { "linear": { "base": 15, "word": 3 } } } },
    "0000000000000000000000000000000000000005": { "builtin": { "name": "modexp", "activate_at": "0x0", "pricing": { "modexp": { "divisor": 20 } } } },
    "0000000000000000000000000000000000000006": { "builtin": { "name": "alt_bn128_add", "activate_at": "0x0", "pricing": { "linear": { "base": 500, "word": 0 } } } },
    "0000000000000000000000000000000000000007": { "builtin": { "name": "alt_bn128_mul", "activate_at": "0x0", "pricing": { "linear": { "base": 40000, "word": 0 } } } },
    "0000000000000000000000000000000000000008": { "builtin": { "name": "alt_bn128_pairing", "activate_at": "0x0", "pricing": { "alt_bn128_pairing": { "base": 100000, "pair": 80000 } } } },
    "0xb0b0a70082bac9d9a7539fba5cac22db8abe2369": { "balance": "1000000000000000000000000" },
    "0xbaba197a32ac03297d30ddbe4a11261fb20aab24": { "balance": "1000000000000000000000000" },
    "0xbebec58f5c462434b16579fc19d808b8232e41b0": { "balance": "1000000000000000000000000" }
  }
}
```

<br />

### Run Parity

Run parity with the following command line, assuming the two files above have been created in your current directory:
```
parity --chain ./bokchain_specs.json --reserved-peers ./bokchain_bootnodes.txt ui

``` 

<br />

### Explorer

See [http://testnet1.bokchain.io:3000/](http://testnet1.bokchain.io:3000/)

<br />

<br />

Enjoy. (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.