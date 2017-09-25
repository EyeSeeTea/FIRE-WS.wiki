# Install

## From sources

For my (@tokand) tests I installed Kamailio 5.0.3 from sources on ArchLinux following this guide:

https://kamailio.org/docs/tutorials/5.0.x/kamailio-install-guide-git/

I had to add some modules to `modules.lst` so it could be started:

```
make include_modules="db_mysql presence presence_xml tls websocket" cfg
```

## Debian/Ubuntu

For Debian/Ubuntu systems it's better to use the official packages, use this guide:

http://kamailio.org/docs/tutorials/devel/kamailio-install-guide-deb/

In addition of `kamailio-mysql-modules`, install the modules equivalent to the `included_modules` shown previously (untested):

```
$ sudo apt-get install kamailio-mysql-modules kamailio-presence-modules kamailio-tls-modules kamailio-websocket-modules`
```

# Setup

I used this mail Kamailio file (though the default included in Kamailio also worked):

https://github.com/saycel/Saycel.Phone/blob/testing/kamailio-setup/kamailio.cfg

To run it in the foreground (better for debugging):

```
$ sudo kamailio -D -f kamailio.cfg
```

Create users using `kamctl` as described in the guides linked before. You should be able now to make calls between users using SIP phones. For my tests I used two Android devices with [CSipSimple](https://play.google.com/store/apps/details?id=com.csipsimple&hl=en).