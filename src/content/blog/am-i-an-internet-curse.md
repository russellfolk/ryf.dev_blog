---
title: "Am I an Internet Curse‽"
description: >-
    Two days, two houses, two internet problems.
    This time it wasn't DNS. Was it me?
pubDate: 2026-12-28
heroImage: '../../assets/am-i-an-internet-curse.png'
heroImageAlt: >-
    A MacBook Pro displaying 30% internet packet loss beside
    a cable modem, firewall, and Circle K Polar Pop on a
    Western leather desk mat, overlooking pecan orchards
    and the Franklin Mountains at sunrise in West Texas.
draft: false
---

## First off, Merry Post-Christmas! 🎅🏻 🎄 🎁

I'm at my parents' house this week, and that means that any homelab projects are *their* 
homelab projects. ☺️ I run as good a network here as I do at my own home, so it should be 
just as rock solid… right…? 🤨

## The Backstory

It's the [second day in a row](/when-you-break-local-dns/) that I've woken up to the 
internet not working quite right! 😤 This time, it wasn't 
[DNS](https://aws.amazon.com/route53/what-is-dns/), though.  I checked! 😒 However, 
figuring out what was wrong turned into quite the adventure.  It started with the 
internet just… not quite working. Applications such as ChatGPT would randomly stop 
letting me communicate, dynamic web pages would lose connectivity, etc.  Meanwhile, my 
local network connection was rock solid. 🤨

First things first, I 
[`ssh`](https://www.cloudflare.com/learning/access-management/what-is-ssh/) into my local 
[Technitium DNS Server](https://technitium.com/dns/), `dns02`.  What do I see?  It's 
working fine… 😵‍💫

## The Investigation

I head back to where they keep their modem, their [OPNsense](https://opnsense.org) box, 
and their [Raspberry Pi](https://www.raspberrypi.com), which runs Technitium (and, by the 
end of this post, will also be running [SmokePing](https://github.com/oetiker/SmokePing)).  
In the past, I've observed issues where the cables seem to have come loose, and I wanted 
to make sure that wasn't the case this time.  I quickly examined the 
[UniFi](https://ui.com) network devices and found that everything seemed to be good.  In 
fact, it occurred to me that if the cables running up to the ceiling and out to the 
access points were finicky, I'd probably be having issues with my Wi-Fi connection, too.  
But I wasn't. It was 💯! 🤔 Curiouser and curiouser…

Okay, let's log in to the web interface of `HomeOne`, their OPNsense box, and see what 
the status is at the network gateway.  Everything seemed to be working there, too. 🤔 
Eventually, I `ssh` into `HomeOne` and start poking around…

```bash
root@HomeOne:~ # netstat -i -b -d -n | grep -E 'Name|igc[01]'
Name         Mtu Network                                   Address                                     Ipkts Ierrs Idrop       Ibytes     Opkts Oerrs       Obytes  Coll  Drop
igc0        1500 <Link#1>                                  00:00:5e:00:53:10                         8451821     0     0   2846822192  14862421     0  14522771638     0     0
igc0           - fe80::%igc0/64                            fe80::200:5eff:fe00:5310%igc0                1330     -     -        95088      3813     -       436930     -     -
igc0           - 10.1.0.0/24                               10.1.0.1                                    34994     -     -      3127811    271651     -    129921593     -     -
igc0           - fdc0:5039:1f3::/64                        fdc0:5039:1f3::256                             24     -     -         1728        82     -         7648     -     -
igc0           - 2603:8083:ea3e:5f00::/64                  2001:db8:1000:5f00:200:5eff:fe00:5310          63     -     -         4836        60     -         4080     -     -
igc1        1500 <Link#2>                                  00:00:5e:00:53:11                        13749777     0     0  14197996587   6925424     0   2382658119     0     0
igc1           - fe80::%igc1/64                            fe80::200:5eff:fe00:5311%igc1                2558     -     -       201604    101425     -      9133179     -     -
igc1           - 198.51.100.0/24                           198.51.100.106                              12790     -     -      2870372     21717     -      9628930     -     -
igc1           - 2001:db8:2000:57:1234:5678:9abc:def0/128  2001:db8:2000:57:1234:5678:9abc:def0        21648     -     -     30359297     22327     -      2153835     -     -
root@HomeOne:~ # dmesg | grep -Ei 'igc[01]|watchdog|timeout'
[1] igc0: <Intel(R) Ethernet Controller I225-V> mem 0x80800000-0x808fffff,0x80900000-0x80903fff irq 18 at device 0.0 on pci1
[1] igc0: EEPROM V1.79-0 eTrack 0x8000023f
[1] igc0: Using 1024 TX descriptors and 1024 RX descriptors
[1] igc0: Using 4 RX queues 4 TX queues
[1] igc0: Using MSI-X interrupts with 5 vectors
[1] igc0: Ethernet address: 00:00:5e:00:53:10
[1] igc0: netmap queues/slots: TX 4/1024, RX 4/1024
[1] igc1: <Intel(R) Ethernet Controller I225-V> mem 0x80500000-0x805fffff,0x80600000-0x80603fff irq 16 at device 0.0 on pci2
[1] igc1: EEPROM V1.79-0 eTrack 0x8000023f
[1] igc1: Using 1024 TX descriptors and 1024 RX descriptors
[1] igc1: Using 4 RX queues 4 TX queues
[1] igc1: Using MSI-X interrupts with 5 vectors
[1] igc1: Ethernet address: 00:00:5e:00:53:11
[1] igc1: netmap queues/slots: TX 4/1024, RX 4/1024
[7] igc1: link state changed to UP
[40] igc1: link state changed to DOWN
[43] igc1: link state changed to UP
[51] igc1: link state changed to DOWN
[81] igc1: link state changed to UP
[153] igc0: link state changed to UP
[157] igc0: link state changed to DOWN
[161] igc0: link state changed to UP
[180] igc1: link state changed to DOWN
[184] igc1: link state changed to UP
[208] igc1: link state changed to DOWN
[211] igc1: link state changed to UP
```

The previous output has been abbreviated for sanity's sake.  Some network addresses and 
hardware identifiers have been changed to protect the innocent.  And possibly the guilty. 😇

## Houston, We Have a Problem! 😤

See those `igc1` link state changes?  Those aren't supposed to keep happening, and they 
were happening a lot. A whole heck of a lot.  In fact, the full log showed 157 
disconnects. 🤦🏻‍♂️ That's actually the WAN NIC, which means something is going wrong with 
the link between the firewall and the modem. The first thing I do is grab another 
Ethernet cable and swap it out. No change. 🤬 I poke around a little more and discover 
that the Spectrum-provided modem and the OPNsense box have negotiated a 2.5 GbE 
connection.

```bash
root@HomeOne:~ # ifconfig igc1 | grep -E 'media|status'
	media: Ethernet autoselect (2500Base-T <full-duplex>)
	status: active
```

Wondering if that might be the issue, I head back to the web interface and manually set 
the link speed to 1 GbE, full-duplex.  While I'm at it, I check some of the other link 
properties, such as Energy-Efficient Ethernet (EEE) and flow control.

```bash
root@HomeOne:~ # sysctl -a | grep -i 'igc.*eee'
hw.igc.eee_setting: 1
dev.igc.1.eee_control: 1
dev.igc.0.eee_control: 1
root@HomeOne:~ # sysctl -a | grep -Ei 'dev.igc.1.*(flow|fc|pause)'
dev.igc.1.mac_stats.unsupported_fc_recvd: 0
dev.igc.1.fc_low_water: 32752
dev.igc.1.fc_high_water: 32768
dev.igc.1.fc: 3
```

In the 
[`igc` driver](https://cgit.freebsd.org/src/tree/sys/dev/igc/if_igc.c?id=542f5d56317e94676cf19cb9d66207bf9a6b6758) 
that [FreeBSD](https://www.freebsd.org)/OPNsense uses, the one `eee_setting` and 
`eee_control` are checks for disabled and 1 means true, which means that EEE was already 
disabled.  Flow control also looks fine to me.  Eventually, with the help of ChatGPT, I 
create a local script, `link_monitor`, which lets me quickly get a count of the number of 
link flaps…

```bash
dmesg | awk '
/igc1: link state changed/ {
    t = $1
    gsub(/[][]/, "", t)
    if (t+0 < previous) {
        output = ""
        count = 0
    }
    output = output $0 "\n"
    if ($0 ~ /DOWN/) count++
    previous = t+0
}
END {
    printf "%sTotal disconnects: %d\n", output, count
}'
```

After a bit of rebooting and all, I see that I'm no longer getting constant disconnects.  
Now the internet just feels "sporadic." 😮‍💨

## Are Things Improving? 🤨 Undetermined…

With a little help from ChatGPT, I decided to ping several destinations simultaneously 
and see if I could narrow down the problem.  Since `dns02` is my only permanent, 
always-on, directly connected \*NIX box here (well, other than the firewall), it was the 
obvious choice. 🤓 I fired up four simultaneous ping sessions targeting the OPNsense 
gateway, Cloudflare, Google, and Cloudflare again over IPv6.  I let them run for about 15 
minutes and collected the results.

Session 1 (OPNsense):
```bash
ping -D -i 0.5 10.1.10.1
--- 10.1.10.1 ping statistics ---
1615 packets transmitted, 1615 received, 0% packet loss, time 826367ms
rtt min/avg/max/mdev = 0.087/0.159/0.266/0.030 ms
```

Session 2 (Cloudflare):
```bash
ping -D -i 0.5 1.1.1.1
--- 1.1.1.1 ping statistics ---
1603 packets transmitted, 1127 received, 29.6943% packet loss, time 808559ms
rtt min/avg/max/mdev = 21.653/44.490/273.696/28.110 ms
```

Session 3 (Google):
```bash
ping -D -i 0.5 8.8.8.8
--- 8.8.8.8 ping statistics ---
1561 packets transmitted, 1126 received, 27.8668% packet loss, time 787532ms
rtt min/avg/max/mdev = 29.084/50.719/246.049/27.495 ms
```

Session 4 (IPv6):
```bash
ping -6 -D -i 0.5 2606:4700:4700::1111
--- 2606:4700:4700::1111 ping statistics ---
1518 packets transmitted, 1040 received, 31.4888% packet loss, time 766086ms
rtt min/avg/max/mdev = 24.623/45.164/258.581/25.579 ms
```

| Destination | Packets Sent | Packets Received | Packet Loss |
|---|---:|---:|---:|
| OPNsense | 1,615 | 1,615 | **0.00%** |
| Cloudflare (IPv4) | 1,603 | 1,127 | 29.69% |
| Google (IPv4) | 1,561 | 1,126 | 27.87% |
| Cloudflare (IPv6) | 1,518 | 1,040 | 31.49% |

Just as I'd suspected, the local network was 💯 rock solid!  The internet, though?  I was 
losing approximately 30% of my packets. 🤦🏻‍♂️ Well, at least I wasn't imagining things. 😒

At this point, it was time to inspect the coaxial connection to the modem.  As I 
unplugged it and pulled it apart, I saw that the coax stuff was all messed up.  There was 
white, powdery residue, and the modem port looked a little corroded.  The cable pin was 
dark, more so than I thought it should be, and also had some of the residue.  I took some 
rubbing alcohol and proceeded to try to clean it up.  I knew I needed to let things dry, 
so I took advantage of the situation and made a run to the nearest Circle K for a Dr 
Pepper.  I figured I'd reconnect everything after my little break.  While I was doing 
this, however, I received a text from Spectrum.  **There's a possible outage in my area!** 
😠 How long have I been troubleshooting my parents' network when Spectrum may have been 
the problem all along? 😡 Of course, that still doesn't explain why the Ethernet link 
between the modem and the firewall were bouncing around like flubber in an enclosed 
basketball court. 🤔

By now, it was rather obvious that I needed to get some actual, honest-to-God monitoring 
in place. 😮‍💨 I started setting up SmokePing on dns02 to give myself some historical data 
to work with.  This is especially important if I need to argue with Spectrum later! 🙄

That, though, is a topic for tomorrow's post.

I won't leave you completely hanging. SmokePing is up and running on `dns02`, and I'll be 
bringing it to my house soon as well… maybe tomorrow!  I'll also be adding other forms of 
logging, monitoring, and alerting as I go. 👨🏻‍💻

Good night, world! 😴