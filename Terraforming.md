# Terraforming
By the term "terraforming" we mean the initial setup of a brand new Ubuntu server.
The setup will install needed software, create an admin user, tweak some system configurations.

## Preparation
Log into the Ubuntu box as root and issue

    apt update
    apt upgrade

Then copy 

    /YadaTools/scripts/terraforming.sh
    /YadaTools/scripts/terraforming.cfg
    /YadaTools/scripts/defaultCourtesyPage

somewhere on the server, like in /tmp

## Launch

Get into the script folder (we assume it's /tmp) and run it:

    cd /tmp
    ./terraforming.sh

You will be given the syntax, that currently is

    terraforming.sh <hostname> <virtualHost> <projectBasePath> [<myip>] [<deployOptions>]

The parameters are:

* `<hostname>`: the value to set for /etc/hostname and Apache servername, but only if cfgHostname=true (see later)
* `<virtualHost>`: the Apache virtual host to set
* `<projectBasePath>`: where all the project files will go locally
* `[<myip>]`: the public IP address, useful when it can't be detected
* `[<deployOptions>]`: override the terraforming.cfg values

