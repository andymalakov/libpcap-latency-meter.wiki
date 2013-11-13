### What is it?
This is a small tool that measures latency between inbound and outbound latency FIX messages. 

### How does it work?
Tool intercepts inbound and outbound TCP packets containing FIX messages. It matches inbound and outbound packets using some kind of correlation key (Usually a value of some FIX tag). It uses time stamp of each packet provided by libpcap to measure the time difference with microsecond precision.

This tool can monitor latency of live network traffic or processof previously captured traffic in pcap format (for example produced by [Wireshark](http://www.wireshark.org/)).

This tool is based on [jNetPcap](http://www.jnetpcap.com/) library, which is in turn is a wrapper around [libpcap](http://www.tcpdump.org/).

###How to use it

[QuickStart]

##Disclaimer

This tool has been tested with WinPcap version 4.1.3 and jNetPcap 1.4.r1425 on Windows 7 SP1 Professional. 

## License
This tool includes [jNetPcap](http://www.jnetpcap.com/) software developed by Sly Technologies and distributed under LGPL license free of charge and royalties.