#Linux walkthrough

The following steps describe how to use this tool on Linux. We used Centos 7.0 (x64).

>The following steps may require root privileges.

##Step 0: Get a copy 

    git clone https://github.com/andymalakov/libpcap-latency-meter.git
    ant buildant 

Steps below assume this library resides in libpcap-latency-meter folder.

##Step 1: LIBPCAP library

Make sure libpcap is installed

    yum install libpcap

Our "Minimal" installation of CentOS came with __libpcap__ 1.5.3 pre-installed. Let's find out where it is (may be needed later):

    #find / -name '*libpcap*'

    /usr/lib64/libpcap.so.1
    /usr/lib64/libpcap.so.1.5.3
    /usr/share/doc/libpcap-1.5.3

##Step 2: jNetPcap (Java wrapper for LIBPCAP)

For CentOS we took RHEL5 x64 version of jNetPcap library from [http://jnetpcap.com/download]. Extract GZ and copy the following files into __libpcap-latency-meter/bin/__:

`jnetpcap.jar libjnetpcap-pcap100.so libjnetpcap.so`

Let's check 

    #ldd bin/libjnetpcap.so

If you see `libpcap.so.0.9.4 => not found`, you may need to define symbolic link:

    #ln -s /usr/lib64/libpcap.so.1  /usr/lib/libpcap.so.0.9.4

jNetPcap 1.4 is upward compatible with Libpcap 1.X.

##Step 3: Verify setup

Let's capture some traffic. First we need to lookup network interfaces:

    #nmcli connection show

    NAME    UUID                                  TYPE            DEVICE
    enp2s0  8f7b42ed-e26a-458e-b072-7b24129da9c7  802-3-ethernet  --
    enp3s0  33d09ea0-0c71-4bd6-a21f-16d30ba74d7c  802-3-ethernet  enp3s0
