[Home](Home)

# My setup for testing the phone.

I have:

[Grandstream](https://www.grandstream.com) GRP2612 phone with firmware version
1.0.7.19 as of 29-Mar-2022. I have tried older firmware with the same result.

[Mikrotik](https://www.mikrotik.com) router model RB751. It may be
10 years old but it does have the latest firmware.

To capture the packets to and from the phone I use the
[Packet Sniffer - Mikrotik](https://wiki.mikrotik.com/wiki/Manual:Tools/Packet_Sniffer)
on the router to send packets to and from the phone to my computer
using the [Tazmen Sniffer Protocol - Wikipedia](http://en.wikipedia.org/wiki/TZSP).
To extract the sniffed packets I use [tzsp2pcap - Github](https://github.com/thefloweringash/tzsp2pcap)

My computer runs macOS. 

To analyse the packet captures I use [Wireshark](https://www.wireshark.org/) and [tcpdump](http://www.tcpdump.org/)

[Home](Home)
