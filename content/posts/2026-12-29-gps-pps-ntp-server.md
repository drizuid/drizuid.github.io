---
title: 'Building a GPS PPS NTP Server with an ESP32'
author: driz
date: '2026-12-29T19:45:00Z'
tags: ["ntp", "gps", "esp32"]
categories: ["Linux", "networking"]
draft: false
summary: My network has been getting its time from a USB GPS receiver passed through to a VM on ESXi. The latency was bad enough that ntpd regularly decided a random server on the internet was more trustworthy than my own GPS. It also meant that any ESXi maintenance took my time server down with it. I had a spare ESP32 sitting around, so I built a small dedicated NTP server with it and a GPS module that has a PPS output. Claude wrote the firmware, I did the rest.
---

My network has been getting its time from a USB GPS receiver passed through to a VM on ESXi. The latency was bad enough that ntpd regularly decided a random server on the internet was more trustworthy than my own GPS. It also meant that any ESXi maintenance took my time server down with it. I had a spare ESP32 sitting around, so I built a small dedicated NTP server with it and a GPS module that has a PPS output. Claude wrote the firmware, I did the rest, and [I only broke DNS and DHCP for the whole house once.](#where-i-broke-dns-and-dhcp-for-the-whole-network)

I originally followed [Millisecond accurate Chrony NTP with a USB GPS for $12 USD](https://austinsnerdythings.com/2021/09/29/millisecond-accurate-chrony-ntp-with-a-usb-gps-for-12-usd/) from Austin's Nerdy Things to prep for this project. It covers a USB GPS without PPS, aims for +/- 10 milliseconds, and does a great job of explaining how to measure and correct the delay. If that's good enough for you, and it is for most people, start there.

### What was wrong with the old one

The old setup was a USB GPS passed through ESXi to a Linux VM, where it showed up as `/dev/ttyACM0`, with gpsd reading it and handing the time to ntpd through shared memory.

```
server 127.127.28.0 minpoll 4 maxpoll 4
fudge 127.127.28.0 stratum 0 refid GPS time1 0.062
```

That `time1 0.062` is the problem in one line. A GPS receiver sends its time as a text sentence over serial, and by the time that sentence has been sent, passed through USB and the hypervisor, and read by gpsd, it's late. `time1` tells ntpd how late, in this case 62ms. The trouble is that the delay isn't constant. When I looked at the history, the offset swung by roughly 9ms over a day, and at one point the GPS was sitting 12-15ms away from the internet time servers.

ntpd compares its sources, and a source that moves around like that doesn't look very good. I noticed when my "stratum 1" server was only a tertiary node, because it had picked an internet server over my GPS. Adding `prefer` to the GPS line and changing `time1` to 0.068 helped, but that's just a better guess at a number that won't sit still.

The other problem was where it lived. With the GPS attached to a VM, patching or rebooting the ESXi host meant no local time server until it came back. Time is one of those things everything else depends on, so I wanted it off of the virtual environment entirely.

### What PPS fixes

PPS stands for pulse per second. Along with the text, many GPS modules have a pin that pulses at the start of every second, and that pulse is typically accurate to well under a microsecond. The text tells you *which* second it is, and the pulse tells you exactly *when* it started. The text can now be late without it mattering, as long as you match it to the right pulse.

You need to get that pulse to something that can timestamp it quickly. A microcontroller is a great fit, since it can react to a pin changing with no USB, hypervisor, or busy operating system in the way.

### The hardware

The ESP32 I had sitting around was a WT32-ETH01, which has Ethernet built in. That's ideal for this, since wifi adds latency that varies, and variable latency is what I was trying to get rid of. The GPS is a GT-U7, which is also the module recommended in the article above, and it has a PPS pin.

* WT32-ETH01 (ESP32 with Ethernet)
* Goouuu Tech GT-U7 GPS module (NEO-6M compatible) with antenna, [this is a newer version of the one I used](https://www.amazon.com/dp/B084MK8BS2)
* 5V USB wall adapter, 1A or better (i used a super old HTC phone brick from 2010 or so)
* Spare USB-A cable, cut and spliced for power
* Female DuPont jumper wires
* Ethernet cable
* USB-to-TTL serial adapter, only needed for flashing my DIYMALL isn't available anymore but [here is an alternative](https://www.amazon.com/dp/B07B5TP67V)
* Pinecil V2 soldering iron with the stock ST-B2 tip
* Anker Nano Charger Neo USB-C PD charger (A120M) and a USB-C to USB-C cable, to power the Pinecil
* Solder, and header pins if your boards don't come with them

On most USB cables red is 5V and black is GND, but verify that with a meter before you connect anything. The board has both a 5V and a 3.3V power pin, but its serial TX/RX pins are 3.3V, so set your serial adapter to 3.3V if it has the option. In my case my USB-to-TTL has TTL levels at 3.3V, pinout is below.

```shell
1 - Black:GND
2 - Blue:CTS
3 - Red:5V
4 - Green:TXD
5 - White:RXD
6 - Yellow:RTS
```

This isn't a step by step build guide, because it's pretty straight forward by looking at the pinouts how to wire it up for both flashing and connecting the gps module.

The pins on both boards are labeled on the back, which helps. This is the WT32-ETH01.

![back of the WT32-ETH01 showing the pinout](</images/gps-pps-ntp-server/wt32-eth01-pinout.jpg>)

### The soldering

I bought the Pinecil and the Anker charger specifically for this project as my soldering iron was about 20 years old, needed a new tip and did not have controllable temperature.

![Pinecil V2 and Anker charger](</images/gps-pps-ntp-server/pinecil-and-anker.jpg>)

The header pins on the GT-U7 needed to be soldered on. This is my first pass. The PPS pin has a nice spike on it, and the solder on GND and VCC balled up on the pin instead of flowing onto the pad.

![first pass at soldering the GT-U7](</images/gps-pps-ntp-server/gt-u7-soldering-1-first-pass.jpg>)

I went back over it a few times to fix the blobs. VCC, RXD, and TXD were looking better here, while PPS and GND were still pretty round. You can also see the full pinout in this one.

![back of the GT-U7 showing the pinout](</images/gps-pps-ntp-server/gt-u7-soldering-2-pinout.jpg>)

![side view of the GT-U7 header pins](</images/gps-pps-ntp-server/gt-u7-soldering-3-side.jpg>)

After some more touch up, this is where I stopped.

![GT-U7 after the last touch up](</images/gps-pps-ntp-server/gt-u7-soldering-4-last-touch-up.jpg>)

![close up of the GT-U7 solder joints](</images/gps-pps-ntp-server/gt-u7-soldering-5-close-up.jpg>)

It won't win any awards, but none of the pins are bridged and it works.

### The firmware

I didn't write the firmware, [Claude](https://claude.com) did, while I handled the hardware and testing it on a real network. Credit where it's due. It's a single .bin file that gets flashed over the serial adapter with Python and `esptool`. You can download it here: [gps-ntp-wt32-eth01.bin](https://github.com/drizuid/ESP32-firmware/blob/main/gps-ntp-wt32-eth01.bin). It was built for the WT32-ETH01, so don't expect it to work on a different ESP32 board.

It answers NTP requests as a stratum 1 server with a refid of `GPS`, and it has a plain text status page that can be easily curled for status checks. This is after about 20 hours of running. I'll note that the gps module is taped to a basement low-e window, barely above ground-level, and i fluctuate between 8-10 satllites.

```shell
state: SYNCED
fix: yes
utc_valid: yes
satellites: 8
pps_count: 74206
seconds_since_sync: 0
crystal_error_ppm: -0.85
ntp_replies: 6702
uptime_s: 74263
```

There are a few things worth breaking down here.
* `pps_count` is 57 behind `uptime_s`. It was also exactly 57 behind when the unit had only been up for 10 minutes, so after the initial startup it looks like it hasn't missed a pulse.
* `crystal_error_ppm` is how far off the ESP32's own crystal is, measured against GPS. At -0.85ppm, it would drift around 73ms per day if nothing corrected it, which is even worse than the original setup.
* `utc_valid` is there because GPS time and UTC are not the same thing, they differ by leap seconds. A receiver can have the time before it knows the right leap second count.

For monitoring my NTP node, I use uptime-kuma. Previously I used a custom script, but now I was able to go simpler

If the page doesn't load, or the state is anything other than `SYNCED`, I get an alert. The keyword is case-sensitive.

![Monitor Type: HTTP(s) - Keyword URL: http://<my ntp ip> Keyword: state: SYNCED](</images/gps-pps-ntp-server/uptime-kuma_ntp.jpg>)

### Moving the network over

About 45 devices were using the old server, so building the new one was only half of the job. For the linux servers, I put the below block into ntp.conf, the change was adding .6 (previously they only pointed to .10 the vm) and adding redundancy where previously i blocked any ntp leaving my network and forced all clients to the vm (which had redundancy)

```
server 192.168.128.6 iburst prefer
server 0.us.pool.ntp.org iburst
server 1.us.pool.ntp.org iburst
server 2.us.pool.ntp.org iburst
```

The ESP32 is preferred, and the three public servers are there as a fallback and a sanity check. With four sources, ntpd can outvote one that goes bad, including mine.

I also had to set NTP in ESXi, update the GPO for all the windows machines, and update the DHCP option.


### A few things came up along the way.

* **My router was hijacking NTP.** I had a NAT rule that redirected any DNS or NTP traffic to my old server, no matter where it was headed. When I queried the new server from another VLAN, the old one answered, and it looked like the new one was stratum 3. I removed NTP from the redirect and added a firewall rule so that every VLAN can reach the new server.
* **systemd-timesyncd only uses one server at a time.** If it fails over to a public server, it doesn't come back to yours until that one fails or the service is restarted. I wanted `prefer` to mean something, so those machines run ntpd now.
* **`noserve` in ntpsec is stricter than you'd think.** Putting `noserve` on `restrict default`, so a client won't serve time to others, also caused ntpsec to drop the replies from its own upstream servers. Applying it only to the internal ranges, with a separate `restrict` line for the time server, worked. The classic ntp package didn't have this problem.

### Where I broke DNS and DHCP for the whole network...

DHCP option 42 tells clients which NTP servers to use. I figured I'd hand out the new server along with the public pool names, so that everyone would have a fallback. Option 42 only accepts IP addresses. Pi-hole does my DHCP and my DNS, dnsmasq saw a hostname where it wanted an IP, and it refused to start.

So for about two minutes, nothing in the house had DNS or DHCP, because of a time server. The fix was to list only the IP.

```
dhcp-option=42,192.168.128.6
```

If you use dnsmasq or Pi-hole, run `dnsmasq --test` (or `pihole-FTL dnsmasq-test`) before you restart it. It would have caught this.

### The result

I sent 30 queries from my NAS to the ESP32, one per second. The round trip was between 0.58ms and 0.98ms, and the ESP32 itself took about 16 microseconds to turn each request around. The NAS clock stayed within 0.14ms of it the whole time. The NAS syncs to this server, so that isn't an independent measurement of its accuracy, but it does show how steady it is. The old setup swung by about 9ms in a day.

The old server is now just another NTP client, with gpsd and everything that went with it removed. I can take ESXi down for maintenance and the network keeps its time source. In fact here is the ntp output from the old server showing how good the new ntp is :)
```shell
     remote                                   refid      st t when poll reach   delay   offset   jitter
=======================================================================================================
*192.168.128.6                           .GPS.            1 u    6 1024  377   0.6081  -0.0267   0.0288
+144.202.62.209                          172.239.42.230   3 u  999 1024  377  25.9071   0.9086   0.9206
+69.197.177.234                          132.163.96.1     2 u  724 1024  377  39.7424   2.5088   0.6510
-2600:1f13:2c1:2e00::be00:5              173.8.172.33     2 u  787 1024  377  77.6509   4.9473   4.4478
```

If you take anything from this, a GPS without PPS will tell you what time it is, but not precisely when. If you're buying a module for this, make sure the PPS pin is actually broken out.

I hope this is useful information, have fun!