Quoting [Wikipedia][1]: "The Link Layer Discovery Protocol (LLDP) is a
vendor-neutral link layer protocol in the Internet Protocol Suite used by
network devices for advertising their identity, capabilities, and neighbors on
an IEEE 802 local area network, principally wired Ethernet."

The document describes basic deployment of LLDP and is meant to be read before
configuring [Data Center Bridging][2], as it uses the LLDP protocol. The
software package employed here is [Open-LLDP][3], but other implementations
exist as well.

#### Table of Contents
1. [Open-LLDP Configuration](#config)
2. [Further Resources](#resources)

<a name="config"/>
Open-LLDP Configuration
-----------------------

Consider the following topology:

```
+--------------+    +--------------------+    +--------------+
|              |    |       switch       |    |              |
| hostA enp6s0--------sw1p5		   sw1p6--------enp6s0 hostB |
|              |    |                    |    |              |
|              |    |                    |    |              |
+--------------+    +--------------------+    +--------------+
```

Start the `lldpad` daemon on `hostA` and `switch`:

```
hostA$ lldpad &

switch$ lldpad &
```

Configure the interfaces to receive and transmit LLDP Data Units (LLDPDU):

```
hostA$ lldptool -L -i enp6s0 adminStatus=rxtx

switch$ lldptool -L -i sw1p5 adminStatus=rxtx
```

Query the LLDP statistics on `switch`'s interface:

```
switch$ lldptool -S -i sw1p5
Total Frames Transmitted        = 5
Total Discarded Frames Received = 0
Total Error Frames Received     = 0
Total Frames Received           = 4
Total Discarded TLVs            = 0
Total Unrecognized TLVs         = 0
Total Ageouts                   = 0
```

Enable the transmission of certain TLVs on `switch`'s interface:

```
switch$ lldptool -T -i sw1p5 -V sysName enableTx=yes
switch$ lldptool -T -i sw1p5 -V portDesc enableTx=yes
switch$ lldptool -T -i sw1p5 -V sysDesc enableTx=yes
switch$ lldptool -T -i sw1p5 -V sysCap enableTx=yes
switch$ lldptool -T -i sw1p5 -V mngAddr ipv4=<management ip>
switch$ lldptool -T -i sw1p5 -V mngAddr enableTx=yes
```

On `hostA` query the received neighbor TLVs:

```
hostA$ lldptool -t -n -i enp6s0
Chassis ID TLV
        MAC: e4:1d:2d:45:a9:f5
Port ID TLV
        MAC: e4:1d:2d:45:a9:f5
Time to Live TLV
        120
Port Description TLV
        Interface  30 as sw1p5
System Name TLV
        r-mgtswd-1007.mtr.labs.mlnx
System Description TLV
        Linux r-mgtswd-1007.mtr.labs.mlnx 4.6.0-rc2idosch+ #78 SMP Tue Apr 12 14:36:07 IDT 2016 x86_64
System Capabilities TLV
        System capabilities:  Bridge
        Enabled capabilities: Bridge
Management Address TLV
        IPv4: 10.209.1.6
        Ifindex: 30
End of LLDPDU TLV
```

To query a specific TLV the `-V` option can be used:

```
hostA$ lldptool -i enp6s0 -t -n -V sysCap
System Capabilities TLV
        System capabilities:  Bridge
        Enabled capabilities: Bridge
```

<a name="resources"/>
Further Resources
-----------------

1. man lldpad
2. man lldptool

[1]: https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol
[2]: Quality-of-Service.md
[3]: http://open-lldp.org/
