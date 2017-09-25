# Install

## From sources

I installed Kamailio 5.0.3 from sources on ArchLinux following this guide:

https://kamailio.org/docs/tutorials/5.0.x/kamailio-install-guide-git/

Using this `modules.lst`:

```
include_modules=db_mysql presence presence_xml tls websocket
```

## Debian/Ubuntu

For Debian/Ubuntu systems you can use this guide (untested):

http://kamailio.org/docs/tutorials/devel/kamailio-install-guide-deb/

In addition of `kamailio-mysql-modules`, install the modules equivalent for the `included_modules` shown previously (untested):

```
$ sudo apt-get install kamailio-mysql-modules kamailio-presence-modules kamailio-tls-modules kamailio-websocket-modules`
```

# Setup

I used this mail Kamailio file (though the default included in Kamailio also worked):

https://github.com/saycel/Saycel.Phone/blob/testing/kamailio-setup/kamailio.cfg

Create users using `kamctl` as described in the guides linked before. You should be able now to make calls between users using SIP phones. For my tests I used two Android devices with [CSipSimple](https://play.google.com/store/apps/details?id=com.csipsimple&hl=en).


