---
title: "What happens when you break local DNS?"
description: >-
    Reckless updates lead to broken DNS. 😬 Of course, you never assume it's the DNS, so 
    you try to troubleshoot other things first, but spoiler alert!  It's ALWAYS DNS.
pubDate: 2026-12-27
heroImage: '../../assets/when-you-break-local-dns.png'
heroImageAlt: >-
    An Amazon Echo Spot displaying 3:07 beside a MacBook
    reporting a failed DNS lookup, a cold bottle of Dr Pepper
    Creamy Coconut, and a homelab server rack, overlooking
    the snow-covered Sandia Mountains at sunrise.
draft: false
---

## The Backstory

Got up and going this morning and found myself facing an Amazon Echo Spot that just 
wasn't working quite right. 😒 That's not all that unusual.  I feel like this unit has 
been cursed since I got it, in fact I had to get in touch with Amazon customer service to 
get my alarms working at one point.  So, I spent some time trying to get it working, shut 
it off and turned it back on again only to have it display the wrong time (about four 
hours behind). 🤨 I tried a couple more times, then looked up how to factory reset the 
thing and went through that.  Here's where things get really annoying… I couldn't join my 
IoT Wi-Fi network! 😤 A few goes at that, including Amazon convinced I didn't know my 
password anymore, and I finally think to look at the rest of the network… In my defense, 
my son's Echo Dot was still working.  I had even been using the Drop In feature to talk 
with him in his room, so it was a weird situation. 🤷🏻‍♂️

Ugh!  So, I run a maybe, possibly, rather intricate homelab setup—at least to normies! 
😝 One of these days I'll get into all the details of the setup, but for this story all 
that matters is my "network brain", an [OPNsense](https://opnsense.org) firewall, and my 
DNS server.  Getting to the firewall from my phone wasn't working, so getting to my 
computer, I was able to 
[`ssh`](https://www.cloudflare.com/learning/access-management/what-is-ssh/) in and set it 
to reboot.  I wait a few moments, see that it's back up, and try again, still nothing… Oh 
no… I finally look at the obvious… The problem it ALWAYS IS… 
[DNS](https://aws.amazon.com/route53/what-is-dns/) (or the Domain Name System, if you are 
unfamiliar with it, which translate human-readable website domain names into web server
IP addresses)… 😮‍💨

I said I run a bit of a setup, right?  For DNS I've been rather enamored with the 
[Technitium DNS Server](https://technitium.com/dns/) for a while now.  It's rather neat 
running a full-featured DNS server out of my homelab!  The application runs from an 
[Arch Linux](https://archlinux.org) virtual machine (VM) that runs atop 
[Proxmox](https://www.proxmox.com/en/).  (A future project of mine is to migrate from 
Proxmox to the [BSD hypervisor (`bhyve`)](https://bhyve.org) on 
[FreeBSD](https://www.freebsd.org), but that will have to wait for another day.)

Anyway, as I am so wont to do, I like to live on the bleeding edge and thus I use 
[Yet Another Yogurt [`yay`]](https://github.com/jguer/yay) to update everything on Arch 
Linux, including packages from the 
[Arch User Repository (AUR)](https://wiki.archlinux.org/title/Arch_User_Repository).  
About 98% of the time, updating willy-nilly is fine, this was one of the 2% cases. 😮‍💨 The 
problem lies with Technitium being written in 
[.NET (pronounced dotnet)](https://dotnet.microsoft.com/en-us/) which is all well and good 
as far as I care—C# is a nice language after all!—but the runtimes are not always fully 
backward compatible.  When I ran my upgrades earlier, probably a day or two before, I 
had updated .NET to version 11 (and removed version 10).  Unfortunately, Technitium 
currently requires the version 10 runtime. 😑 Add to this the fact that Technitium didn't 
immediately crash and I found myself facing a dilemma first thing in the morning. 😴

I did get everything up and going again, but it just took me a little bit of time.  I'll 
use this to document the steps so that the next time it happens, I can look it up and go 
from there quickly!  (This is an idea I owe completely to 
[Dan Langille](https://www.langille.org) and his 
[FreeBSD Diary™️](https://www.freebsddiary.org).)

## The Investigation

The first thing I had to do was SSH into my VM and see what was going on.

```bash
dns01% sudo systemctl status dns --no-pager -l
● dns.service - Technitium DNS Server
     Loaded: loaded (/etc/systemd/system/dns.service; enabled; preset: disabled)
     Active: activating (auto-restart) (Result: exit-code) since Sun 2026-12-27 13:15:03 MST; 4s ago
 Invocation: 6f0e36ed9ac34fd8a5d98632c285e615
    Process: 46571 ExecStart=/usr/bin/dotnet /opt/technitium/dns/DnsServerApp.dll /etc/dns (code=exited, status=150)
   Main PID: 46571 (code=exited, status=150)
   Mem peak: 2.2M
        CPU: 21ms
```

Well, Technitium certainly isn't working!  I've got an exit status of 150 and I'm not 
sure why.  I just know it's crashed, but with DNS down, looking that up presents a bit of 
a problem.  I really don't want to configure temporary DNS servers across my machines 
just to undo everything once I have it all fixed on my Technitium server.

As I'm writing this, I did my due diligence and googled the error code.  Unsurprisingly, 
it told me it's a .NET problem, "Technitium DNS Server crashing with exit status 150 
indicates a missing or outdated .NET runtime required by the application."  The citation 
that their AI Overview gave me led me to 
[this](https://github.com/community-scripts/ProxmoxVE/issues/14045) GitHub issue in the 
ProxmoxVE community-scripts repo.

However, I hadn't googled this yet, so let's go with the next step I took, looking at the
system logs. 😬

```bash
dns01% sudo journalctl -u dns -n 50 --no-pager
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Architecture: x64
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Framework: 'Microsoft.NETCore.App', version '10.0.0' (x64)
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: .NET location: /usr/share/dotnet/
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: The following frameworks were found:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]:   11.0.1 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Learn more:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: https://aka.ms/dotnet/app-launch-failed
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: To install missing framework, download:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore>
Dec 27 13:14:53 dns01.<redacted> systemd[1]: dns.service: Main process exited, code=exited, status=150/n/a
Dec 27 13:14:53 dns01.<redacted> systemd[1]: dns.service: Failed with result 'exit-code'.
Dec 27 13:15:03 dns01.<redacted> systemd[1]: dns.service: Scheduled restart job, restart counter is at 47.
Dec 27 13:15:03 dns01.<redacted> systemd[1]: Started Technitium DNS Server.
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: You must install or update .NET to run this application.
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: App: /opt/technitium/dns/DnsServerApp.dll
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Architecture: x64
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Framework: 'Microsoft.NETCore.App', version '10.0.0' (x64)
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: .NET location: /usr/share/dotnet/
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: The following frameworks were found:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]:   11.0.1 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Learn more:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: https://aka.ms/dotnet/app-launch-failed
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: To install missing framework, download:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore>
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Architecture: x64
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Framework: 'Microsoft.NETCore.App', version '10.0.0' (x64)
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: .NET location: /usr/share/dotnet/
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: The following frameworks were found:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]:   11.0.1 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: Learn more:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: https://aka.ms/dotnet/app-launch-failed
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: To install missing framework, download:
Dec 27 13:14:53 dns01.<redacted> dns-server[767]: https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore.App&framework_version=10.0.0&arch=x64&rid=arch-x64&os=arch
Dec 27 13:14:53 dns01.<redacted> systemd[1]: dns.service: Main process exited, code=exited, status=150/n/a
Dec 27 13:14:53 dns01.<redacted> systemd[1]: dns.service: Failed with result 'exit-code'.
Dec 27 13:15:03 dns01.<redacted> systemd[1]: dns.service: Scheduled restart job, restart counter is at 47.
Dec 27 13:15:03 dns01.<redacted> systemd[1]: Started Technitium DNS Server.
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: You must install or update .NET to run this application.
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: App: /opt/technitium/dns/DnsServerApp.dll
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Architecture: x64
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Framework: 'Microsoft.NETCore.App', version '10.0.0' (x64)
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: .NET location: /usr/share/dotnet/
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: The following frameworks were found:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]:   11.0.1 at [/usr/share/dotnet/shared/Microsoft.NETCore.App]
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: Learn more:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: https://aka.ms/dotnet/app-launch-failed
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: To install missing framework, download:
Dec 27 13:15:03 dns01.<redacted> dns-server[780]: https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore.App&framework_version=10.0.0&arch=x64&rid=arch-x64&os=arch
Dec 27 13:15:03 dns01.<redacted> systemd[1]: dns.service: Main process exited, code=exited, status=150/n/a
Dec 27 13:15:03 dns01.<redacted> systemd[1]: dns.service: Failed with result 'exit-code'.
Dec 27 13:15:15 dns01.<redacted> systemd[1]: dns.service: Scheduled restart job, restart counter is at 48.
```

## The Diagnosis

Ahh, this is so much more useful!  I apparently had upgraded from .NET version 10 to .NET 
version 11.  Let's be honest, that truly tracks for me… 😁 YOLO! 😂 Now, I just need to 
figure out what I need to install for that.  Turns out I need both `dotnet-runtime-10.0` 
and `aspnet-runtime-10.0`.  The reason for both is that the ASP.NET Core runtime is the 
web server and HTTP libraries (normally all I would think that I'd need), but the .NET 
base runtime contains the core execution engine and is a requirement of ASP.NET, so even 
if I didn't install it, it would be pulled as a dependency…

## The Solution

There was only one small problem… I didn't have DNS so I couldn't use 
[`pacman`](https://wiki.archlinux.org/title/Pacman) to install .NET! 😤 Oh well, I just 
need to set up a temporary `/etc/resolv.conf` on my VM to pull the packages, then I'll 
restore it afterward.

```bash
dns01% sudo cp -L /etc/resolv.conf /etc/resolv.conf.bak
dns01% printf 'nameserver 1.1.1.1\nnameserver 1.0.0.1\n' | sudo tee /etc/resolv.conf
nameserver 1.1.1.1
nameserver 1.0.0.1
```

Now that I have DNS "working" again, I can install my packages.  I'm going to go through 
the normal `pacman` instead of `yay` because I don't need the AUR for this and I want it 
to be a bit more of a controlled install.

```bash
dns01% sudo pacman -S dotnet-runtime-10.0 aspnet-runtime-10.0
resolving dependencies...
looking for conflicting packages...

Packages (2) aspnet-runtime-10.0-10.0.16.sdk116-1  dotnet-runtime-10.0-10.0.16.sdk116-1

Total Installed Size:  96.70 MiB

:: Proceed with installation? [Y/n] y
(2/2) checking keys in keyring                                                   [##############################################] 100%
(2/2) checking package integrity                                                 [##############################################] 100%
(2/2) loading package files                                                      [##############################################] 100%
(2/2) checking for file conflicts                                                [##############################################] 100%
(2/2) checking available disk space                                              [##############################################] 100%
:: Processing package changes...
(1/2) installing dotnet-runtime-10.0                                             [##############################################] 100%
Optional dependencies for dotnet-runtime-10.0
    lttng-ust2.12: CoreCLR tracing
(2/2) installing aspnet-runtime-10.0                                             [##############################################] 100%
Optional dependencies for aspnet-runtime-10.0
    bash-completion: Bash completion support
:: Running post-transaction hooks...
(1/1) Arming ConditionNeedsUpdate...
```

Okay, .NET version 10 is back on the box, now let's restore my normal DNS settings 
because I'm 💯 confident that fixed it! 😅

```bash
dns01% sudo cp -L /etc/resolv.conf.bak /etc/resolv.conf

dns01% sudo rm /etc/resolv.conf.bak
```

However, if I wanted to verify things were working instead of YOLOing it, I would use 
`dig` and `getent hosts`.  However, `dig` requires that you install the `bind` package on 
Arch Linux.  My network is setup as IPv6 first, so `gentent hosts` returns an IPv6 
result, thus I need to specify that I want the `AAAA` record.  In contrast, I can specify 
with `A` that I want the IPv4 record.  Using the `+short` option returns only the 
associated IP address, be it v4 or v6.

```bash
dns01% dig @127.0.0.1 archlinux.org A +short
209.126.35.79
dns01% dig @127.0.0.1 archlinux.org AAAA +short
2604:cac0:a104:d::3
dns01% getent hosts archlinux.org
2604:cac0:a104:d::3 archlinux.org
```

Okay, only thing left to do now is to restart Technitium and verify that DNS is working…

```bash
dns01% sudo systemctl restart dns
dns01% sudo systemctl status dns --no-pager -l
● dns.service - Technitium DNS Server
     Loaded: loaded (/etc/systemd/system/dns.service; enabled; preset: disabled)
     Active: active (running) since Sun 2026-12-27 14:00:29 MST; 9h ago
 Invocation: 1cfcb76f3c0b485ba1c53483cedbf615
   Main PID: 350 (dotnet)
      Tasks: 24 (limit: 2316)
     Memory: 1G (peak: 1.7G, swap: 49.2M, swap peak: 884.3M, zswap: 2.1M)
        CPU: 6min 13.340s
     CGroup: /system.slice/dns.service
             └─350 /usr/bin/dotnet /opt/technitium/dns/DnsServerApp.dll /etc/dns

Dec 27 14:00:29 dns01.<redacted> systemd[1]: Started Technitium DNS Server.
Dec 27 14:00:30 dns01.<redacted> dns-server[350]: Technitium DNS Server v15.6.2 was started successfully.
Dec 27 14:00:30 dns01.<redacted> dns-server[350]: Started on: 12/27/2026 2:00:29 PM Local Time
Dec 27 14:00:30 dns01.<redacted> dns-server[350]: Using config folder: /etc/dns
Dec 27 14:00:30 dns01.<redacted> dns-server[350]:
Dec 27 14:00:30 dns01.<redacted> dns-server[350]: Note: Open https://dns01:53443 in web browser to access web console.
Dec 27 14:00:30 dns01.<redacted> dns-server[350]:
Dec 27 14:00:30 dns01.<redacted> dns-server[350]: Press [CTRL + C] to stop...
```

## The Conclusion

This whole process took me about 15–20 minutes from start to finish (don't mind the 
timestamps, I recreated some of these logs because I didn't record the information this 
morning when I was going through it).  I decided to go back and log this as a blog post 
today, because like I mentioned earlier, I really respect Dan Langille's efforts to log 
stuff on his blog which I first heard about on the 
[TechSNAP podcast](https://techsnap.systems) once a part of 
[Jupiter Broadcasting](https://www.jupiterbroadcasting.com) but now retired.

Anyway, this whole adventure resulted in me having to reconfigure a bunch of devices 
whose network settings I'd unnecessarily reset, all because I didn't follow the golden 
rule… it's ALWAYS DNS. 🤦🏻‍♂️

Until next time, y'all! 👨🏻‍💻