Welcome to the EthVoter wiki!

## Table Of Contents

* [Set Up Virtual Server](#set-up-virtual-server)
  * [Users](#users)
* [Set Up The Parity Node](#set-up-the-parity-node)

<br />

<hr />

## Set Up Virtual Server

* Hosted on `172.104.5.185`, this is a [Linode 2GB](https://www.linode.com/pricing) plan costing USD 10 per month for a 2Gb RAM 30Gb storage server.
* Set up the DNS `ethvoter.thedao.fund` to point to `172.104.5.185`

<br />

### Users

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