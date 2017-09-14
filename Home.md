Welcome to the EthVoter wiki!

Ethereum Australia Dev Swamp invite link [https://t.me/joinchat/Ep-XOg7FABl_7cIy7GcVUA](https://t.me/joinchat/Ep-XOg7FABl_7cIy7GcVUA)

NOTE: This is not a set up for a highly secured environment, but more a sandbox for developing Ethereum Dapps and Ethereum based web services.

We will start with the Ethereum Ropsten test network - see [If you need some Ropsten Testnet ethers...](https://www.reddit.com/r/ethdev/comments/61zdn8/if_you_need_some_ropsten_testnet_ethers/) for details on connecting to the Ropsten network, and/or to get some Ropsten testnet ethers.

<br />

<hr />

## Table Of Contents

* [Set Up Virtual Server](#set-up-virtual-server)
  * [Set Up Users](#set-up-users)
  * [Set Up Apache](#set-up-apache)
  * [Other Virtual Server Housekeeping Tasks](#other-virtual-server-housekeeping-tasks)
* [Set Up The Parity Node](#set-up-the-parity-node)
  * [Set Up The Parity Binaries](#set-up-the-parity-binaries)
  * [Set Up The Parity Service](#set-up-the-parity-service)
  * [Control The Parity Service](#control-the-partiy-service)
* [Set Up The Go Ethereum Environment](#set-up-the-go-ethereum-environment)
  * [Set Up The Geth Binaries](#set-up-the-geth-binaries)
  * [Use The Geth JavaScript Console](#use-the-geth-javascript-console)

<br />

<hr />

## Set Up Virtual Server

* Hosted on `172.104.5.185`, this is a [Linode 2GB](https://www.linode.com/pricing) plan costing USD 10 per month for a 2Gb RAM 30Gb storage server.
* Set up the DNS `ethvoter.thedao.fund` to point to `172.104.5.185`
* Installed Ubuntu 16.04 LTS Disk

<br />

### Set Up Users

* The host is created with a root user account
* The root user can then set up additional non-root user accounts using the commands:

      # Sets up the user's account
      adduser {username}
      # Provide the user with `sudo` execute-action-as-superuser access
      usermod -aG sudo {username}
      # Provide the user with admin access, e.g. tail -f /var/log/syslog
      sudo usermod -aG adm {username}
* The user can then log in using `ssh {username}@ethvoter.thedao.fund`
* The user can change their password using the command `passwd`

<br />

### Set Up Apache

    sudo apt-get -y install apache2

You can now browse [http://ethvoter.thedao.fund/](http://ethvoter.thedao.fund/).

The webpages can be customised on the virtual server in the directory `/var/www/html/`.

<br />

### Other Virtual Server Housekeeping Tasks

    # Set hostname to "ethvoter"
    sudo hostname ethvoter

Update `/etc/hosts` and `/etc/hostname` to make the change above survive reboots

    $ cat /etc/hosts
    127.0.0.1	localhost
    127.0.1.1	ethvoter.members.linode.com	ethvoter
    ...

    $ cat /etc/hostname
    ethvoter

Disable `root` login

    $ sudo vi /etc/ssh/sshd_config
    ...
    PermitRootLogin no
    ...

    # Reload sshd daemon for the new settings to take effect
    $ sudo systemctl reload sshd

<br />

<hr />

## Set Up The Parity Node

We will be using the Parity node software to set up a connection to the Ethereum blockchain.

<br />

### Set Up The Parity Binaries

From https://github.com/paritytech/parity/releases, download the Linux x86_64 .deb file. For example:

    $ wget http://parity-downloads-mirror.parity.io/v1.7.0/x86_64-unknown-linux-gnu/parity_1.7.0_amd64.deb
    $ sudo apt install ./parity_1.7.0_amd64.deb

    $ which parity
    /usr/bin/parity

<br />

### Set Up The Parity Service

We will use the [systemd](https://wiki.debian.org/systemd) service framework

    $ vi /etc/systemd/system/parity.service
    [Unit]
    Description=Parity
    
    [Service]
    Type=simple
    User={your username}
    Restart=always
    # Mainnet
    # ExecStart=/usr/bin/parity --warp --port 30303 --jsonrpc-port 8545 --no-dapps --no-ui
    # Ropsten
    ExecStart=/usr/bin/parity --chain ropsten --warp --port 30303 --jsonrpc-port 8545 --no-dapps --no-ui

    [Install]
    WantedBy=default.target

<br />

### Control The Parity Service

    # Start service
    sudo systemctl start parity
    # Stop service
    sudo systemctl stop parity
    # View all logs
    sudo journalctl -u parity
    # Tail log
    sudo journalctl -f -u parity

<br />

<hr />

## Set Up The Go Ethereum Environment

We will be using Go Ethereum (`geth`) as a command line JavaScript console.

<br />

### Set Up The Geth Binaries

From [https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu](https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu):

    $ sudo apt-get install software-properties-common
    $ sudo add-apt-repository -y ppa:ethereum/ethereum
    $ sudo apt-get update
    $ sudo apt-get install ethereum

    $ which geth
    /usr/bin/geth

<br />

### Use The Geth JavaScript Console

    geth attach rpc:http://localhost:8545

```javascript
> eth.syncing
false
> eth.blockNumber
4272289
> eth.getBlock("latest")
{
  author: "0x829bd824b016326a401d083b33d092293333a830",
  difficulty: 2288477945824471,
  extraData: "0xe4b883e5bda9e7a59ee4bb99e9b1bc",
  gasLimit: 6738666,
  gasUsed: 4148659,
  hash: "0x5fe0743e95339fbcb5df38f6b9b5178508b08aee9787559918f7e0a1092e90b3",
  logsBloom: "0x2140...4000",
  miner: "0x829bd824b016326a401d083b33d092293333a830",
  mixHash: "0x0cfd9216c0174a9991a0bcc6186f1cf2f1a6711e015b55873bd1a159a7a27f51",
  nonce: "0x4306bf140450c273",
  number: 4272289,
  parentHash: "0x8bd3d9d2fedac89b413010f7211770c72adbab2d42df14e5afb4573e4a70755e",
  receiptsRoot: "0xc947de7603468b520c5da43780cd0f70bdfad63a1b2bbaa67321ebd7b4a32793",
  sealFields: ["0xa00cfd9216c0174a9991a0bcc6186f1cf2f1a6711e015b55873bd1a159a7a27f51", "0x884306bf140450c273"],
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  size: 19088,
  stateRoot: "0xa6a684968f1cea57435cfab9ccd4c5004928bf5c8738b7557a09ecf30819eb0b",
  timestamp: 1505373561,
  totalDifficulty: 927392860016645793913,
  transactions: ["0x9c9370a5edd5d448f21f2d870cb3202505fda016a94325def3bc6204a2f36c90", "0x250c25860a681b286ac2c6f55ffd19a851fddefbefcf1aa5d7bb36a286d2f536", "0xe747a0e320df4b5e5616ca6e547ff425520cf9b6c7bacb8776580800106df727", ..., "0x8923499cf9abe9f46696cbc89cadb2f7ee561c1feaff5f125c3ca757636e2c86"],
  transactionsRoot: "0x291f1259aa7970b9194cfc922ec508d6370195899d217813f01c91c25e26f4a7",
  uncles: []
}
```