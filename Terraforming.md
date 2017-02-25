# Terraforming
By the term "terraforming" we mean the initial setup of a brand new Ubuntu server.
The setup will install needed software, create an admin user, tweak some system configurations.

## Preparation
Decide which user you want to create on the server. It is good practice to use something different than "root" to log via ssh, to improve security. Let's assume it will be "myuser".

Create a public/private key pair for the user. [TODO link to info]  
On Windows you can use puttygen [TODO link]:
* run PUTTYGEN.EXE
* Set the key type (e.g. SSH-2 RSA)
* Set the Number of bits (e.g. 2048)
* Generate
* Key comment: myuser
* Do not set a passphrase
* Copy the "Public key for pasting into OpenSSH..." and save it as e.g. "myuser.authorized_keys2"
* Save the public key e.g. as "myuser.public.txt"
* Save the private key as e.g. "myuser.ppk"
* Conversions > Export OpenSSH key as e.g. "myuser.pem"

The file names can be anything you wish.

Edit /YadaTools/scripts/terraforming.cfg to tweak your configuration:

    cgfUser=myuser
    cfgUserPwd=eib47gss8eofg74
    cfgAuthorizedKeys="copy the content of myuser.authorized_keys2 inside these quotes"
    cfgHostname=true
    cfgPkgJava="openjdk-8-jdk"
    cfgPkgTomcat="tomcat8 tomcat8-admin libtcnative-1"
	cfgTomcatUser=tomcat8
	cfgTomcatRam=1024m
	cfgTomcatTimeout=20000
	cfgTomcatManagerPwd=euis47htfe7ui
	cfgPkgMysql="mysql-server-5.7"
	cfgMysqlRootPwd=sincol
	cfgPkgApache="apache2"
	cfgPkgModJk="libapache2-mod-jk"
	cfgPkgOther="imagemagick unzip"
	cfgEmail=true

Log into the Ubuntu box as root and issue

    apt update
    apt upgrade

Then copy 

    /YadaTools/scripts/terraforming.sh
    /YadaTools/scripts/terraforming.cfg
    /YadaTools/scripts/defaultCourtesyPage

somewhere on the server, like in /tmp or /root (to preserve them for reference).

## Launch

Get into the script folder (we assume it's /root) and run it:

    cd /root
    ./terraforming.sh

You will be given the syntax, that currently is

    terraforming.sh <hostname> <virtualHost> <projectBasePath> [<myip>] [<deployOptions>]

The parameters are:

* `<hostname>`: the value to set for /etc/hostname and Apache servername, but only if cfgHostname=true (see later)
* `<virtualHost>`: the Apache virtual host to set
* `<projectBasePath>`: where all the project files will go locally
* `[<myip>]`: the public IP address, useful when it can't be detected
* `[<deployOptions>]`: override the terraforming.cfg values

Run the terraforming script with e.g.

    ./terraforming.sh mydomain mydomain.com /srv/myprj 1.20.3.40


