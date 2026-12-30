---
title: "Adventures in the Candlekeep Jails"
description: >-
    Two days, two houses, two internet problems.
    This time it wasn't DNS. Was it me?
pubDate: 2026-12-29
heroImage: '../../assets/adventures-in-candlekeep-jails.png'
heroImageAlt: >-
    Candlekeep towers above the rocky cliffs of the Sword
    Coast at sunset. Beastie, the FreeBSD mascot, grins from
    behind the iron bars of a cliffside jail cell adorned
    with a shield bearing the PostgreSQL elephant.
draft: true
---

## Hey Dummy, What Happened to the Monitoring? 🕵🏻‍♂️

Originally, I planned to continue my series on internet failures and monitoring in 
general, but after getting an initial setup of 
[SmokePing](https://github.com/oetiker/SmokePing) working on `dns02` I wanted to get a 
more persistent and better solution running rather than constantly writing to a microSD 
card on the Raspberry Pi.  Using my home server, `Candlekeep`, sounded like a no brainer!  
However, apparently, I needed to read more documentation before I got started. 😮‍💨

## About `Candlekeep`

`Candlekeep` is a FreeBSD v15.2 server that sits in my house.  It's a fairly beefy, for 
me, machine that initially served merely a file server.  Given its good specs, I decided 
to allow it to host some 
[FreeBSD Jails](https://docs.freebsd.org/en/books/handbook/jails/), initially just a 
database jail, and later probably some virtual machines via 
[BSD hypervisor (`bhyve`)](https://bhyve.org).  To start with though, I spent a few hours 
setting up a simple jail for hosting [PostgreSQL](https://www.postgresql.org) but ran 
into a very interesting speed-cap issue.

### Quick Aside

`Candlekeep` is 💯
[Z File System (`ZFS`)](https://docs.freebsd.org/en/books/handbook/zfs/) thanks to the 
influence of [Allan Jude](https://allanjude.com) on me, first through the 
[TechSNAP podcast](https://techsnap.systems) and [BSD Now](https://www.bsdnow.tv/) 
podcasts, then through the [2.5 Admins](https://2.5admins.com) podcast.  Needless to say, 
`Candlekeep` has two different `ZFS` pools (`zpool`) that have data.  `codex` is the 
system mirror and is composed of two solid-state drives (SSD).  `vault` is the storage 
array which is made of three mirrors of spinning rust™️ 🤭 drives.

First things first, let's enable jails using the sysrc command which adds that to my 
`/etc/rc.conf` file.

```bash
sudo sysrc jail_enable="YES"
```

Next, I'm going to set up my datasets and get everything setup.  I want to set a default 
dataset to hold my jail infrastructure and have it mounted under the root of `Candlekeep` 
under `/usr/local/jails`.  The default compression algorithm (which is inherited by child 
datasets) is `lz4` and no `atime` (writes whenever a file is touched) will be recorded.  
`media` will hold the installation archives, `templates` will be used for jail templates 
[future expansion], and `containers` will hold the actual root file system of the jails.

```bash
sudo zfs create -o mountpoint=/usr/local/jails -o compression=lz4 -o atime=off codex/jails
sudo zfs create codex/jails/media
sudo zfs create codex/jails/templates
sudo zfs create codex/jails/containers
```

Now, I need to actually create the datasets to hold the jail.  `db01` will be my first, 
and primary, database jail which will host an instance of `PostgreSQL`.  I want to limit 
it to 16GB, which should be enough for everything, especially since the actual databases 
will be stored over on `vault`.  Speaking of that, I'm going to create the default place 
to store databases, with the same compression and atime defaults I used before.  Then I'm 
going to create a spot for `db01`.  Under `db01` is where things get a little bit 
interesting…  I want three datasets, one for the data (the databases 🤭), one for the 
write-ahead logs (WAL), and one for database backups.  I'm using a record size of `32K`, 
which differs from the default of `128K`, because that should match the page size of 
PostgreSQL.  The write-ahead log I just want to re-confirm is `128K`.  Then, the backups 
is using both a `1M` record size and a slower but stronger compression.  The backups will 
hopefully be rarely accessed, thus the stronger compression (longer to decompress and 
access but less storage used), and storing just large files, thus the bigger record size.

```bash
sudo zfs create -o refquota=16G codex/jails/containers/db01
sudo zfs create -o compression=lz4 -o atime=off -o sync=standard vault/databases
sudo zfs create vault/databases/db01
sudo zfs create -o recordsize=32K vault/databases/db01/data
sudo zfs create -o recordsize=128K vault/databases/db01/wal
sudo zfs create -o recordsize=1M -o compression=zstd-6 vault/databases/db01/backups
```

With the datasets created, it's time to create some directories for db01 to store the 
trusted repository key fingerprints so that I could use pkg, the cache location that 
package archives are stored, and the database location for tracking packages that are 
installed.  Those trusted repository key fingerprints?  That's what establishes the 
**chain of trust** for our installation.

```bash
sudo mkdir -p /usr/local/jails/containers/db01/usr/share
sudo mkdir -p /usr/local/jails/containers/db01/var/cache/pkg
sudo mkdir -p /usr/local/jails/containers/db01/var/db/pkg
sudo cp -a /usr/share/keys /usr/local/jails/containers/db01/usr/share/
```

Now that everything is ready, we're going to install the jail userland, `FreeBSD` version 
15.2! 🥳 We'll use `pkg` because we're using `pkgbase` to install making sure to set the 
correct root directory which is where the jail will thing it's `/` root file system 
resides at.  Once that's done, we'll take a quick `zfs` snapshot so we can always return 
to the default install if necessary.

```bash
pkg --rootdir /usr/local/jails/containers/db01 install -r FreeBSD-base FreeBSD-set-base-jail
sudo zfs snapshot codex/jails/containers/db01@base-15.2
```

Woohoo! 🥳 The jail is ready!  Now lets set up the network it will be using, in my case, 
`Candlekeep` resides on one 
[VLAN](https://zeronetworks.com/blog/what-is-a-vlan-definition-core-components-and-segmentation-strategies) 
and I want this jail, and probably any others, to run on my demilitarized zone 
[DMZ](https://csrc.nist.gov/glossary/term/demilitarized_zone) VLAN (`10`).  To do this I 
need to create the VLAN, named `vlan10`, and choose the tag, in this case `10`, and 
attach it to `ix0`, my network card.  I then need to create a network bridge which 
functions as the virtual equivalent of a real-life switch and attach it to `vlan10` so 
that my network traffic is tagged and untagged correctly.  I can then use `ifconfig` to 
verify that they are created correctly.

```bash
sudo ifconfig vlan10 create
sudo ifconfig vlan10 vlan 10 vlandev ix0 up
sudo ifconfig bridge10 create
sudo ifconfig bridge10 addm vlan10 up

russell@candlekeep:~ $ ifconfig vlan10
vlan10: flags=1008943<UP,BROADCAST,RUNNING,PROMISC,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=4600303<RXCSUM,TXCSUM,TSO4,TSO6,RXCSUM_IPV6,TXCSUM_IPV6,MEXTPG>
	ether 98:b7:85:21:10:d9
	groups: vlan
	vlan: 10 vlanproto: 802.1q vlanpcp: 0 parent interface: ix0
	media: Ethernet autoselect (10Gbase-T <full-duplex>)
	status: active
	nd6 options=29<PERFORMNUD,IFDISABLED,AUTO_LINKLOCAL>
russell@candlekeep:~ $ ifconfig bridge10
bridge10: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=10<VLAN_HWTAGGING>
	ether 58:9c:fc:10:ba:ea
	id 00:00:00:00:00:00 priority 32768 hellotime 2 fwddelay 15
	maxage 20 holdcnt 6 proto rstp maxaddr 2000 timeout 1200
	root id 00:00:00:00:00:00 priority 32768 ifcost 0 port 0
	bridge flags=0<>
	member: vlan10 flags=143<LEARNING,DISCOVER,AUTOEDGE,AUTOPTP>
	        port 6 priority 128 path cost 2000 vlan protocol 802.1q
	groups: bridge
	nd6 options=9<PERFORMNUD,IFDISABLED>
```

After testing nothing is broken, probably shouldn't have been so willy nilly as I'm a few 
hundred miles away… 😅 I made the changes permanent with `sysrc`.

```bash
russell@candlekeep:~ $ sudo sysrc cloned_interfaces+=" vlan10"
cloned_interfaces:  -> vlan10
russell@candlekeep:~ $ sudo sysrc cloned_interfaces+=" bridge10"
cloned_interfaces: vlan10 -> vlan10 bridge10
russell@candlekeep:~ $ sudo sysrc create_args_vlan10="vlan 10 vlandev ix0"
create_args_vlan10:  -> vlan 10 vlandev ix0
russell@candlekeep:~ $ sudo sysrc ifconfig_vlan10="up"
ifconfig_vlan10:  -> up
russell@candlekeep:~ $ sudo sysrc ifconfig_bridge10="addm vlan10 up"
ifconfig_bridge10:  -> addm vlan10 up
```

##### Here's where I'm stopping tonight 😴

`mkdir -p /usr/local/jails/containers/db01/var/db/postgres/data18`
`mkdir -p /usr/local/jails/containers/db01/var/db/postgres/wal18`
`mkdir -p /usr/local/jails/containers/db01/var/backups/postgres`

`vim /etc/fstab.db01`
```file
# PostgreSQL data
/vault/databases/db01/data /usr/local/jails/containers/db01/var/db/postgres/data18 nullfs rw 0 0

# PostgreSQL write-ahead logs
/vault/databases/db01/wal /usr/local/jails/containers/db01/var/db/postgres/wal18 nullfs rw 0 0

# PostgreSQL backups
/vault/databases/db01/backups /usr/local/jails/containers/db01/var/backups/postgresql nullfs rw 0 0
```

`vim /etc/jail.conf.d/db01.conf`
```file
db01 {
    # Identity
    host.hostname = "db01.dmz.russell.internal.folkfamily.cloud";
    path = "/usr/local/jails/containers/db01";

    # Execution
    exec.clean;
    exec.start = "/bin/sh /etc/rc";
    exec.stop = "/bin/sh /etc/rc.shutdown";
    exec.consolelog = "/var/log/jail_db01_console.log";
    persist;

    # Filesystems
    mount.devfs;
    devfs_ruleset = 4;
    mount.fstab = "/etc/fstab.db01";

    # Network isolation
    vnet;
    vnet.interface = "epair20b";

    # Verify storage before startup
    exec.prestart = "/sbin/zfs list -H vault/databases/db01/data";
    exec.prestart += "/sbin/zfs list -H vault/databases/db01/wal";
    exec.prestart += "/sbin/zfs list -H vault/databases/db01/backups";

    # Create virtual network interfaces
    exec.prestart += "/sbin/ifconfig epair20 create";
    exec.prestart += "/sbin/ifconfig epair20a description jail-db01 up";
    exec.prestart += "/sbin/ifconfig bridge10 addm epair20a";

    # Remove virtual network interfaces
    exec.poststop = "/sbin/ifconfig bridge10 deletem epair20a";
    exec.poststop += "/sbin/ifconfig epair20a destroy";

    # Private System V IPC namespaces
    sysvmsg = new;
    sysvsem = new;
    sysvshm = new;

    # Permit diagnostic ping
    allow.raw_sockets;
}
```

`vim /usr/local/jails/containers/db01/etc/rc.conf`

```file
# Identity
hostname="db01.dmz.russell.internal.folkfamily.cloud"

# IPv4
ifconfig_epair20b="inet 10.0.10.20/24"
defaultrouter="10.0.10.1"

# IPv6
ifconfig_epair20b_ipv6="inet6 fdc8:9a25:9fe1:1::1020 prefixlen 64 accept_rtadv"
rtsold_enable="YES"

# Services
sshd_enable="NO"
sendmail_enable="NONE"
syslogd_flags="-ss"
```

`vim /usr/local/jails/containers/db01/etc/resolv.conf`

```file
search dmz.russell.internal.folkfamily.cloud russell.internal.folkfamily.cloud
nameserver 10.0.10.2
nameserver 10.1.10.2
nameserver fdc8:9a25:9fe1:1::1002
nameserver fdc0:5039:1f3:1::1002
```

`vim /usr/local/jails/containers/db01/etc/hosts`

```file
::1                     localhost localhost.localdomain
127.0.0.1               localhost localhost.localdomain

10.0.10.20              db01.dmz.russell.internal.folkfamily.cloud db01
fdc8:9a25:9fe1:1::1020  db01.dmz.russell.internal.folkfamily.cloud db01
```

Inherit the local timezone from the host.  PostgreSQL will be configured to use UTC seperately.

`cp /etc/localtime /usr/local/jails/containers/db01/etc/localtime`

`service jail start db01`

```
russell@candlekeep:~ $ sudo jls
   JID  IP Address      Hostname                      Path
     1                  db01.dmz.russell.internal.fol /usr/local/jails/containers/db01
russell@candlekeep:~ $ sudo jls -v -j db01
   JID  Hostname                      Path
        Name                          State
        CPUSetID
        IP Address(es)
     1  db01.dmz.russell.internal.fol /usr/local/jails/containers/db01
        db01                          ACTIVE
        3
russell@candlekeep:~ $ ifconfig bridge10
bridge10: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=10<VLAN_HWTAGGING>
	ether 58:9c:fc:10:ba:ea
	id 00:00:00:00:00:00 priority 32768 hellotime 2 fwddelay 15
	maxage 20 holdcnt 6 proto rstp maxaddr 2000 timeout 1200
	root id 00:00:00:00:00:00 priority 32768 ifcost 0 port 0
	bridge flags=0<>
	member: epair20a flags=143<LEARNING,DISCOVER,AUTOEDGE,AUTOPTP>
	        port 8 priority 128 path cost 2000 vlan protocol 802.1q
	member: vlan10 flags=143<LEARNING,DISCOVER,AUTOEDGE,AUTOPTP>
	        port 6 priority 128 path cost 2000 vlan protocol 802.1q
	groups: bridge
	nd6 options=9<PERFORMNUD,IFDISABLED>
```

You can verify by looking at the startup log.

```
russell@candlekeep:~ $ sudo cat /var/log/jail_db01_console.log
ELF ldconfig path: /lib /usr/lib
32-bit compatibility ldconfig path:
Setting hostname: db01.dmz.russell.internal.folkfamily.cloud.
Starting Network: lo0 epair20b.
lo0: flags=1008049<UP,LOOPBACK,RUNNING,MULTICAST,LOWER_UP> metric 0 mtu 16384
	options=680003<RXCSUM,TXCSUM,LINKSTATE,RXCSUM_IPV6,TXCSUM_IPV6>
	inet 127.0.0.1 netmask 0xff000000
	inet6 ::1 prefixlen 128
	inet6 fe80::1%lo0 prefixlen 64 scopeid 0xa
	groups: lo
	nd6 options=21<PERFORMNUD,AUTO_LINKLOCAL>
epair20b: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=60001b<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,RXCSUM_IPV6,TXCSUM_IPV6>
	ether 58:9c:fc:10:0e:bb
	inet 10.0.10.20 netmask 0xffffff00 broadcast 10.0.10.255
	inet6 fe80::5a9c:fcff:fe10:ebb%epair20b prefixlen 64 scopeid 0x9
	inet6 fdc8:9a25:9fe1:1::1020 prefixlen 64
	inet6 fdc8:9a25:9fe1:1:5a9c:fcff:fe10:ebb prefixlen 64 autoconf pltime 86400 vltime 86400
	inet6 2601:8c0:1000:4cf1:5a9c:fcff:fe10:ebb prefixlen 64 autoconf pltime 86400 vltime 86400
	groups: epair
	media: Ethernet 10Gbase-T (10Gbase-T <full-duplex>)
	status: active
	nd6 options=23<PERFORMNUD,ACCEPT_RTADV,AUTO_LINKLOCAL>
Starting rtsold.
add net default: gateway 10.0.10.1
add net fe80::: gateway ::1
add net ff02::: gateway ::1
add net ::ffff:0.0.0.0: gateway ::1
add net ::0.0.0.0: gateway ::1
Updating /var/run/os-release done.
Updating motd:.
Clearing /tmp (X related).
Creating and/or trimming log files.
Starting syslogd.
Starting cron.

Tue Dec 29 16:59:05 MST 2026
```

`jexec db01 /bin/sh`

```
# hostname
db01.dmz.russell.internal.folkfamily.cloud
# freebsd-version -ru
15.2-RELEASE
15.2-RELEASE
# ifconfig
lo0: flags=1008049<UP,LOOPBACK,RUNNING,MULTICAST,LOWER_UP> metric 0 mtu 16384
	options=680003<RXCSUM,TXCSUM,LINKSTATE,RXCSUM_IPV6,TXCSUM_IPV6>
	inet 127.0.0.1 netmask 0xff000000
	inet6 ::1 prefixlen 128
	inet6 fe80::1%lo0 prefixlen 64 scopeid 0xa
	groups: lo
	nd6 options=21<PERFORMNUD,AUTO_LINKLOCAL>
epair20b: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=60001b<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,RXCSUM_IPV6,TXCSUM_IPV6>
	ether 58:9c:fc:10:0e:bb
	inet 10.0.10.20 netmask 0xffffff00 broadcast 10.0.10.255
	inet6 fe80::5a9c:fcff:fe10:ebb%epair20b prefixlen 64 scopeid 0x9
	inet6 fdc8:9a25:9fe1:1::1020 prefixlen 64
	inet6 fdc8:9a25:9fe1:1:5a9c:fcff:fe10:ebb prefixlen 64 autoconf pltime 86400 vltime 86400
	inet6 2601:8c0:1000:4cf1:5a9c:fcff:fe10:ebb prefixlen 64 autoconf pltime 86400 vltime 86400
	groups: epair
	media: Ethernet 10Gbase-T (10Gbase-T <full-duplex>)
	status: active
	nd6 options=23<PERFORMNUD,ACCEPT_RTADV,AUTO_LINKLOCAL>
# netstat -rn
Routing tables

Internet:
Destination        Gateway            Flags         Netif Expire
default            10.0.10.1          UGS        epair20b
10.0.10.0/24       link#9             U          epair20b
10.0.10.20         link#10            UHS             lo0
127.0.0.1          link#10            UH              lo0

Internet6:
Destination                       Gateway                       Flags         Netif Expire
::/96                             link#10                       URS             lo0
default                           fe80::f690:eaff:fe00:8c62%epair20b UG     epair20b
::1                               link#10                       UHS             lo0
::ffff:0.0.0.0/96                 link#10                       URS             lo0
2601:8c0:1000:4cf1::/64           link#9                        U          epair20b
2601:8c0:1000:4cf1:5a9c:fcff:fe10:ebb link#10                   UHS             lo0
fdc8:9a25:9fe1:1::/64             link#9                        U          epair20b
fdc8:9a25:9fe1:1::1020            link#10                       UHS             lo0
fdc8:9a25:9fe1:1:5a9c:fcff:fe10:ebb link#10                     UHS             lo0
fe80::%lo0/10                     link#10                       URS             lo0
fe80::%epair20b/64                link#9                        U          epair20b
fe80::5a9c:fcff:fe10:ebb%lo0      link#10                       UHS             lo0
fe80::%lo0/64                     link#10                       U               lo0
fe80::1%lo0                       link#10                       UHS             lo0
ff02::/16                         link#10                       URS             lo0
# df -h
Filesystem                     Size    Used   Avail Capacity  Mounted on
codex/jails/containers/db01     16G    528M     15G     3%    /
# ping google.com
PING(56=40+8+8 bytes) 2601:8c0:1000:4cf1:5a9c:fcff:fe10:ebb --> 2607:f8b0:4001:c79::66
16 bytes from 2607:f8b0:4001:c79::66, icmp_seq=0 hlim=103 time=43.138 ms
16 bytes from 2607:f8b0:4001:c79::66, icmp_seq=1 hlim=103 time=40.380 ms
16 bytes from 2607:f8b0:4001:c79::66, icmp_seq=2 hlim=103 time=41.803 ms
^C
--- google.com ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 40.380/41.774/43.138/1.126 ms
# ping -c 3 10.0.10.1
PING 10.0.10.1 (10.0.10.1): 56 data bytes
^C
--- 10.0.10.1 ping statistics ---
3 packets transmitted, 0 packets received, 100.0% packet loss
# ping -c 3 10.0.10.2
PING 10.0.10.2 (10.0.10.2): 56 data bytes
64 bytes from 10.0.10.2: icmp_seq=0 ttl=64 time=0.740 ms
64 bytes from 10.0.10.2: icmp_seq=1 ttl=64 time=0.581 ms
64 bytes from 10.0.10.2: icmp_seq=2 ttl=64 time=0.804 ms

--- 10.0.10.2 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 0.581/0.709/0.804/0.094 ms
# ping -c 3 1.1.1.1
PING 1.1.1.1 (1.1.1.1): 56 data bytes
64 bytes from 1.1.1.1: icmp_seq=0 ttl=55 time=27.166 ms
64 bytes from 1.1.1.1: icmp_seq=1 ttl=55 time=15.359 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=55 time=16.408 ms

--- 1.1.1.1 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 15.359/19.644/27.166/5.336 ms
# ping -6 -c 3 2606:4700:4700::1111
PING(56=40+8+8 bytes) 2601:8c0:1000:4cf1:5a9c:fcff:fe10:ebb --> 2606:4700:4700::1111
16 bytes from 2606:4700:4700::1111, icmp_seq=0 hlim=55 time=26.764 ms
16 bytes from 2606:4700:4700::1111, icmp_seq=1 hlim=55 time=27.061 ms
16 bytes from 2606:4700:4700::1111, icmp_seq=2 hlim=55 time=17.410 ms

--- 2606:4700:4700::1111 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 17.410/23.745/27.061/4.481 ms
# getent hosts pkg.freebsd.org
2001:4978:1000:1395::50:2  pkgmir.geo.freebsd.org  pkg.freebsd.org
163.237.194.42    pkgmir.geo.freebsd.org  pkg.freebsd.org
# getent hosts dns01.dmz.russell.internal.folkfamily.cloud
fdc8:9a25:9fe1:1::1002  dns01.dmz.russell.internal.folkfamily.cloud
10.0.10.2         dns01.dmz.russell.internal.folkfamily.cloud
# pkg update
The package management tool is not yet installed on your system.
Do you want to fetch and install it now? [y/N]: y
```

Well that's annoying, to install package was stuck at 16.4 kB/s for an install of the 
`pkg`, about 6MB, it was going to take almost 45 minutes! 😡 Turns out it's an issue with 
LRO being enabled on a bridged network!  Here's a current change under review, 
[Differential > D62491](https://reviews.freebsd.org/D62491) to allow this to work.
this to occur without the  