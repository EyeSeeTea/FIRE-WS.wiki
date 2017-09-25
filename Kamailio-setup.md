# Install

## From sources

Kamailio stable (5.0.3) installed from sources on Amazon Linux following this guide:

https://kamailio.org/docs/tutorials/5.0.x/kamailio-install-guide-git/

```
$ sudo yum install bison flex mysql-devel libxml2-devel libunistring-devel
$ make include_modules="db_mysql presence presence_xml tls websocket" cfg
$ make all
$ sudo make install
```

## Debian/Ubuntu

For Debian/Ubuntu systems we could use the official packages, use this guide:

http://kamailio.org/docs/tutorials/devel/kamailio-install-guide-deb/

In addition of `kamailio-mysql-modules`, install the modules equivalent to the `included_modules` shown previously (untested):

```
$ sudo apt-get install kamailio-mysql-modules kamailio-presence-modules kamailio-tls-modules kamailio-websocket-modules`
```

# Setup

If installed in a EC2 instance make sure you open TCP:5060 and UPD:5060 in your security group.

We can use this [main](https://github.com/saycel/Saycel.Phone/blob/testing/kamailio-setup/kamailio.cfg) kamailio file. Copy it to `/usr/local/kamailio/etc/kamailio/kamailio.cfg` and tweak it to look like this:

```
# kamailio.cfg
...
#!substdef "!MY_IP_ADDR!172.31.45.96!g"
#!substdef "!MY_DOMAIN!dev.eyeseetea.com!g"
...
#!define DBURL "mysql://kamailio:kamailiorw@localhost/kamailio"
mpath="/usr/local/kamailio/lib64/kamailio/modules/"
...
modparam("tls", "config", "/usr/local/kamailio/etc/kamailio/tls.cfg")
...
```

Use this self-signed certificate (pem/key files) from [kamailio-nsq](https://github.com/weave-lab/kamailio-nsq/blob/master/env/kamailio/) and copy to the required path (`/usr/local/kamailio/etc/kamailio/`)

Create users using `kamctl` as described in the guides linked before. 

```
$ kamctl add 1 SOMEPASSWORD
$ kamctl add 2 SOMEOTHERPASSWORD
```

# Start/stop the daemon

```
$ sudo /usr/local/kamailio/sbin/kamctl start
$ sudo /usr/local/kamailio/sbin/kamctl stop
```

# Test on a SIP Phone

Using [CSipSimple](https://play.google.com/store/apps/details?id=com.csipsimple&hl=en):

Accounts -> Add account -> Generic wizards -> Basic

- Name: 1@dev.est
- User: 1
- Server: dev.eyeseetea.com:5060
- Password: SOMEPASSWORD