# Deploying inventaire.io



## on Ubuntu 16.04

This is the default environment of this project: see [inventaire/inventaire-deploy](https://github.com/inventaire/inventaire-deploy)



## on Void-Linux amd64



Installed on void-linux with `Linux 4.1.5_1 #1 SMP PREEMPT Tue Aug 11 06:23:05 UTC 2015 x86_64 GNU/Linux`:



 * `bash-4.3.042_3`  The GNU Bourne Again Shell

 * `couchdb-1.6.1_6` A document-oriented database

 * `erlang-18.2.1_1` Concurrent functional programming language developed by Ericsson

 * `gcc-c++-4.9.3_3` The GNU C Compiler - C++ support

 * `git-all-2.7.1_1` GIT Tree History Storage Tool - meta-package for complete Git installation

 * `nodejs-4.2.6_2`  Evented I/O for V8 javascript



Before doing anything, you need to update `xbps` database and, do a full upgrade (void-linux use rolling-release method, so, its before for everyone).



``` sh

# update xbps database

xbps-install -S

xbps-install -u

```



`inventaire` use `node.js` and some other tools.



``` sh

# installing tools

xbps-install nodejs bash gcc-c++ git-all

```



You should add a new system user for `inventaire`, for security and isolation.



``` sh

# adding inventaire user

# note: please use 'usermod -s /usr/bin/nologin inventaire'

# after inventaire.io configuration

adduser -m -r -b /home/inventaire -d /home/inventaire inventaire

```



Now, you can install `inventaire` with last release via github.



``` sh

# log with inventaire user

su - inventaire



# clone inventaire repository

# if you have some issue with certificate use:

#  git config --global http.sslVerify false

git clone https://github.com/inventaire/inventaire.git

cd inventaire



# finally install inventaire.io

# if you have some issue with certificate, you can set registry

# with:

#   npm config set registry http://registry.npmjs.org/

# on some system I have encountered some issue with certs

# you can also launch this command (not recommended):

#   npm --ca=null --registry=http://registry.npmjs.org/ install

npm install

npm run install-client

```



Now, you can start inventaire.io.



```

npm start

```



You'll have this output (with error, because database is not currently set):



```

> inventaire@2.1.0 start /home/inventaire/inventaire

> coffee server.coffee



env: default

port: 3006

host: localhost

geo openned

geo openned

meta openned

cache openned

****** prerender access restriction disabled ******

{ ip: null, quota: 500 }

-----

analytics openned

[2016-02-17 08:17:19:804] info - americano | Routes loaded.

mailer disabled

activity summary disabled

[2016-02-17 08:17:19:834] info - americano | Configuration for development loaded.

inventaire server is listening on port 3006...

logs archived

****** users last seq ******

0

-----

users not found: creating

startup: 4451ms

items not found: creating

transactions not found: creating

comments not found: creating

entities not found: creating

analytics not found: creating

notifications not found: creating

****** users follow err ******

Error: connect ECONNREFUSED 127.0.0.1:5984

  at Object.exports._errnoException (util.js:870:11)

  at exports._exceptionWithHostPort (util.js:893:20)

  at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1063:14)

```



### Configuring CouchDB on Void-Linux



First step, we need `couchdb`.



``` sh

xbps-install couchdb

```



CouchDB service need to be activated on runit.



``` sh

cd /etc/runit/default

ln -s /etc/sv/couchdb .

```



You can start couchdb now...



``` sh

sv start couchdb

```



... and check if it run well.



``` sh

# check runit service

sv status couchdb



# check PID presence

ps aux | grep couchdb



# check if couchdb is bind on port 5984

netstat -nlpt|grep "127.0.0.1:5984"

```



If this application run on your laptop, you can access to the couchdb page management at http://127.0.0.1:5984/_utils/. If its on a remote server, you can use ssh forwarding instead of configuring on external or public IP address: `ssh -l youruser -L 5984:127.0.0.1:5984 yourremoteserver`. You should read [couchdb guide](http://guide.couchdb.org/) if its the first time you use couchdb.



inventaire need a couchdb user (for security). Before creating a new user, we need a new administrator account. By default, couchdb is in "admin party" mode, so, all user can do everything on your server, not good right?



``` sh

# changing local.ini configuration attribute

# couchdb need write access to this file for updating

# admin account password

cd /etc/couchdb

chown couchdb:root local.ini



# normally, last section configuration is for admin

# users.

PASSWORD=$(openssl rand -base64 32)

echo "secureadmin password is: ${PASSWORD}"



echo "admin = yourpassword" >> local.ini

echo "anotheradmin = youranotherpassword" >> local.ini

echo "secureadmin = ${PASSWORD}" >> local.ini



# now restart couchdb service

sv restart couchdb



# and check if password was updated to hash

# e.g. test = -pbkdf2-1922744cc9a16c263922e3891f86ad3c2adb4531,49c24b5e838ee0d222293f3570b44849,10

cat local.ini | grep -e '^admin =' -e '^anotheradmin =' -e '^secureadmin ='



# if its okay, change access right

chown root:root local.ini

```



ok, good, we have some admins on our couchdb instance... Now, we need a dedicated user for inventaire database. Before continue, we need `curl`, not installed by default on void-linux.



``` sh

# install curl

xbps-install curl



MYADMIN="admin"

MYPASSWORD="yourpassword"

MYHOST="localhost"

MYPORT="5984"

HOST="http://${MYAMDIN}:${MYHOST}@${MYHOST}:${MYPORT}"



INV_USER="inventaire"

INV_PASS="inventairepassword"



# adding user inventaire

curl -X PUT ${HOST}/_users/org.couchdb.user:inventaire \

     -H "Accept: application/json" \

     -H "Content-Type: application/json" \

     -d '{"name": "'${INV_USER}'", "password": "'${INV_PASS}'", "roles": [], "type": "user"}'



# we need to check if user was successfully created on our instance

curl -X POST ${HOST}/_session -d "name=${INV_USER}&password=${INV_PASS}"



# now... inventaire user need to have ONLY ACCESS to inventaire database

# so 1. create database

#    2. create access

curl -X POST ${HOST}/inventaire

curl -X PUT ${HOST}/inventaire/_security \

     -H "Content-Type: application/json" \

     -d '{"admins": { "names": [], "roles": [] }, "members": { "names": ["inventaire"], "roles": [] } }'

```



You are now ready to configure inventaire!



``` sh

# add your username and password into default.coffee

# configuration file in section db:

cd /home/inventaire/inventaire/default.coffee

vi default.conf

```



You can start inventaire.io now! :D



```

cd /home/inventaire/inventaire

nohup npm start &

```



After doing that, you have access to your inventaire.io service on http://localhost:3006.



## on FreeBSD 10-RELEASE amd64

see [Deploying documentation request](https://github.com/inventaire/inventaire/issues/59)



### with jail



Since FreeBSD 10, `jail` command use `/etc/jail.conf` for all new jails. In this parts, I will show you how to create a thin jail for `inventaire`.



Before continue, you should read [`pkg`](https://www.freebsd.org/cgi/man.cgi?query=pkg&apropos=0&sektion=0&manpath=FreeBSD+10.0-RELEASE&arch=default&format=html) and [`jail`](https://www.freebsd.org/cgi/man.cgi?query=jail&apropos=0&sektion=0&manpath=FreeBSD+10.0-RELEASE&arch=default&format=html) manual pages.



We use `pkg` on this documentation, but, you can also use `ports` and manually build `node.js` from source. We also use jail and [`zfs`](https://www.freebsd.org/cgi/man.cgi?query=zfs&apropos=0&sektion=0&manpath=FreeBSD+10.0-RELEASE&arch=default&format=html), so, read the doc about these tools if you have some issue. :)



### with iocage



[`iocage`](https://iocage.readthedocs.org/en/latest/) is like docker for linux system. This command use jail as container and is normally compatible with manual installation.



``` sh

pkg install iocage

```



### with ezjail



`ezjail` is the old simple way for deploying jail on FreeBSD.



``` sh

pkg install ezjail

```



## on OpenBSD 5.8 amd64



Before continue, please read [`ports`](http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man7/ports.7?query=ports&arch=amd64) and [`packages`](http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man7/packages.7?query=packages&sec=7&arch=amd64) manual from OpenBSD man page.



``` sh

pkg_add node

```



## on NetBSD 7.0 amd64



Please read [`pkgsrc` guide](https://www.netbsd.org/docs/pkgsrc/) before continue.



``` sh

pkg_add nodejs

```



# References



## Void-Linux



 * https://wiki.voidlinux.eu/Main_Page



## CouchDB



 * http://docs.couchdb.org/en/stable/

 * http://docs.couchdb.org/en/stable/intro/security.html



## npm/node



 * https://github.com/npm/npm/issues/1273

 * https://github.com/webpack/webpack/issues/1435



## coffee-script



 * https://www.npmjs.com/package/coffee-script
