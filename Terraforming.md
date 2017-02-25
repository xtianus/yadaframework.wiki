# Purpose
By the term "terraforming" we mean the initial automatic setup of a brand new Ubuntu server.
The setup will install needed software, create an admin user, tweak some system configurations.
The most common operations are:
* create a new user for ssh login via public key and no password
* disable password and root login
* install apache, tomcat and mod-jk, mysql, ...
* configure apache to serve tomcat pages via mod-jk and static pages directly

and much more.

# Preparation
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

# Launch
Get into the script folder (we assume it's /root) and run it:

    cd /root
    bash terraforming.sh

You will be given the syntax, that currently is

    terraforming.sh <hostname> <virtualHost> <projectBasePath> [<myip>] [<deployOptions>]

The parameters are:

* `<hostname>`: the value to set for /etc/hostname and Apache servername, but only if cfgHostname=true (see later)
* `<virtualHost>`: the Apache virtual host to set
* `<projectBasePath>`: where all the project files will go locally
* `[<myip>]`: the public IP address, useful when it can't be detected
* `[<deployOptions>]`: override the terraforming.cfg values

Run the terraforming script with e.g.

    bash terraforming.sh mydomain mydomain.com /srv/myprj 1.20.3.40

# Finishing up
Some configurations might not have been set automatically.
At the time of writing the /etc/hosts file is not set:

    vi /etc/hosts
    127.0.0.1 localhost.localdomain localhost mydomain 

You should also check the files in 

    /etc/apache2/sites-available

deleting the ones you don't need.

# Check
Now you can't login anymore as root. You need to configure ssh login with the new user and the private key.  
In putty do the following:
* Set the Host Name
* In "Window" set a higher "Lines of scrollback" value (e.g. 20000)
* In "Window > Translation" set the "Remote character set" to UTF-8
* In "Connection > Data" set the "Auto-login username" to e.g. myuser
* In "Connection > SSH > Auth > Private key file for authentication" browse to your private ppk file you saved previously, e.g. "myuser.ppk"
* In "Session" set a name in "Saved Sessions" and Save
* Open

You should enter the server with no further prompts.

The initial login screen shows a framed hostname. If the frame is not right you can edit it with

    sudo vi /etc/bash.bashrc

Scroll to the bottom of the file and change the echo.





