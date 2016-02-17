# Deploying inventaire.io

## on Ubuntu 12.04 > 15.10
This is the default environment of this project

## on Void-Linux amd64 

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

# Inventaire.io Configuration

## Configuring Backend