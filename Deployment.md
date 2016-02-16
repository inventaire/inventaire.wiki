## Ubuntu 12.04 > 15.10
This is the default environment of this project

## FreeBSD (10-release)
see [Deploying documentation request](https://github.com/inventaire/inventaire/issues/59)

### With jail 

Since FreeBSD 10, `jail` command use `/etc/jail.conf` for all new jails. In this parts, I will show you how to create a thin jail for `inventaire`. 

### with iocage 

```
pkg install iocage
```

### with ezjail

```
pkg install ezjail
```

## OpenBSD (5.8)

```
pkg_add node
```