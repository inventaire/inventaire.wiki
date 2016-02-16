# Deploying inventaire.io

## on Ubuntu 12.04 > 15.10
This is the default environment of this project

## on Void-Linux armv7 (BeagleBoneBlack)

``` sh
# update xbps database
xbps-install -S

# install node.js
xbps-install nodejs

# adding inventaire user
# note: please use 'usermod -s /usr/bin/nologin inventaire'
# after inventaire.io configuration
adduser -m -r -b /home/inventaire -d /home/inventaire inventaire
su - inventaire

# clone inventaire repository
# if you have some issue with certificate use:
#  git config --global http.sslVerify false
git clone https://github.com/inventaire/inventaire.git
cd inventaire

# finally install inventaire.io
# if you have some issue with certificate, you can set registry
# with: 
#  npm config set registry http://registry.npmjs.org/
npm install
```

## on FreeBSD 10-release - amd64
see [Deploying documentation request](https://github.com/inventaire/inventaire/issues/59)

### with jail 

Since FreeBSD 10, `jail` command use `/etc/jail.conf` for all new jails. In this parts, I will show you how to create a thin jail for `inventaire`. 

### with iocage 

``` sh 
pkg install iocage
```

### with ezjail

``` sh 
pkg install ezjail
```

## on OpenBSD 5.8 - amd64

``` sh
pkg_add node
```