Welcome to the EthVoter wiki!

Ethereum Australia Dev Swamp invite link [https://t.me/joinchat/Ep-XOg7FABl_7cIy7GcVUA](https://t.me/joinchat/Ep-XOg7FABl_7cIy7GcVUA)

NOTE: This is not a set up for a highly secured environment, but more a sandbox for developing Ethereum Dapps and Ethereum based web services.

<br />

<hr />

## Table Of Contents

* [Set Up Virtual Server](#set-up-virtual-server)
  * [Set Up Users](#set-up-users)
* [Set Up The Parity Node](#set-up-the-parity-node)
  * [Set Up The Parity Binaries](#set-up-the-parity-binaries)
  * [Set Up The Parity Service](#set-up-the-parity-service)
  * [Control The Parity Service](#control-the-partiy-service)
* [Set Up The Go Ethereum Environment](#set-up-the-go-ethereum-environment)
  * [Set Up The Geth Binaries](#set-up-the-geth-binaries)

<br />

<hr />

## Set Up Virtual Server

* Hosted on `172.104.5.185`, this is a [Linode 2GB](https://www.linode.com/pricing) plan costing USD 10 per month for a 2Gb RAM 30Gb storage server.
* Set up the DNS `ethvoter.thedao.fund` to point to `172.104.5.185`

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

<hr />

## Set Up The Parity Node

We will be using the Parity node software to set up a connection to the Ethereum blockchain.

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
    ExecStart=/usr/bin/parity --warp --port 30303 --jsonrpc-port 8545 --no-dapps --no-ui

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

### Set Up The Geth Binaries

From [https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu](https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu):

    $ sudo apt-get install software-properties-common
    $ sudo add-apt-repository -y ppa:ethereum/ethereum
    $ sudo apt-get update
    $ sudo apt-get install ethereum

    $ which geth
    /usr/bin/geth

<br />