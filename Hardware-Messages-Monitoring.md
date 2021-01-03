The driver communicates with the device using Ethernet packets called
[Ethernet Management Datagrams (EMADs)][1]. As of Linux 4.8, it has
become possible to monitor all messages sent between the driver and the
device using a kernel tracepoint called `devlink:devlink_hwmsg`.

For debugging, EMADs can be recorded to a PCAP file and dissected using
Wireshark.

This page describes how to record the packets and dissect them.

##### Table of Contents
1. [Record EMADs](#record-emads)
1. [Dissect EMADs](#dissect-emads)
	1. [Windows Guide](#windows-guide)
	1. [Linux Guide](#linux-guide)
1. [Filter EMADs](#Filter-emads)

Record EMADs
------------

Using `devlink-hwmsg.py` it is possible to hook on the
`devlink:devlink_hwmsg` tracepoint and record events into a PCAP file.

Hardware message packets contain data in a custom TLV-based format. The
tool `bwz.py` can be used to filter the data based on values inside
individual TLV fields, and to slice the data (i.e., omit some TLV
records or remove the TLV headers altogether).

The scripts may be found in the following repository in
`Debugging/EMADs` folder:

```
switch$ git clone https://github.com/Mellanox/mlxsw.git
```

Connect to the switch and run:

```
switch$ ./devlink-hwmsg.py | ./bwz.py -s buf -w emad.pcap -t 1
```

This command will record the EMADs into `emad.pcap` with LINKTYPE=1
(i.e., Ethernet) in the PCAP header.

`bwz` depends on `pcapy`, a Python package for processing PCAP files.
`devlink-hwmsg` depends on `python3-perf` package.

It is also possible to record EMADs using the [`emadump` utility][5], as
explained [here][6].

Dissect EMADs
-------------

### Windows Guide

#### EMAD Dissector Installation

This phase should be done once.

1. Download the latest stable release of [Wireshark][3]
2. Open Wireshark, click Help → About Wireshark
3. Go to 'Folders' tab
4. Copy the [EMAD dissector][2] to 'Personal Plugins' or 'Global
   Plugins' folder
5. Reopen Wireshark or use Ctrl+Shift+L to reload Lua plugins
6. Go to 'Plugins' tab
7. Make sure that `emad_dissector` appears in the list

#### Load PCAP file and dissect the EMADs

1. Open Wireshark, click File → Open
2. Choose the PCAP file

##### View the payload of the EMADs
![figure 1](pictures/wireshark_1.png)

### Linux Guide

#### Wireshark Installation

Install the latest stable release of Wireshark:

```
$ sudo dnf install wireshark
```

#### Load EMAD dissector and PCAP file

1. Download the [EMAD dissector][2]

2. Instruct Wireshark to use the EMAD dissector and dissect `emad.pcap`

	```
	$ wireshark -X lua_script:emad_dissector.lua -r emad.pcap
	```

At this point a window similar to the one
[above](#view-the-payload-of-the-emads) should be presented.


Filter EMADs
------------

Wireshark allows filtering packets by their fields. For example, it is
possible to filter all the EMADs with a specific register ID:
![figure 2](pictures/wireshark_2.png)

**NOTE:** A full list of the available protocols and fields is available
through the menu View → Internals → Supported Protocols:
![figure 3](pictures/wireshark_3.png)

More information appears in [Wireshark documentation][4].

[1]: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/commit/?id=4ec14b7634b298186f18f65d959354dc3c60e02c
[2]: https://github.com/Mellanox/mlxsw/blob/master/Debugging/EMADs/emad_dissector.lua
[3]: https://www.wireshark.org/download.html
[4]: https://wiki.wireshark.org/DisplayFilters
[5]: https://github.com/Mellanox/mlxsw/blob/master/Debugging/libbpf-tools/
[6]: https://github.com/Mellanox/mlxsw/blob/master/Debugging/libbpf-tools/src/emadump_example.txt
