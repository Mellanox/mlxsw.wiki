##### Table of Contents
1. [Port Identification](#portid)
2. [Physical Port Identification](#physid)
  1. [Using udev rules](#udev)
  2. [Using ethtool](#ethtool)
3. [Port Administrative State](#admin)
4. [Port MTU](#mtu)
5. [Port Speed](#speed)
6. [Port Statistics](#stats)
  1. [Software Statistics](#swstats)
  2. [Hardware Statistics](#hwstats)
    1. [Notes](#hwstats_notes)
  3. [Resetting Statistics](#reset_stats)
7. [Port Splitting](#portsplit)
  1. [Splitting](#splitting)
  2. [Unsplitting](#unsplitting)
8. [Further Resources](#resources)

<a name="portid"/>
Port Identification
-------------------

Management ports do not use the same driver as the front panel ports and can
therefore be distinguished using the Linux `ethtool` utility.

Example output for a management port on a Mellanox SN2700 switch:

```
$ ethtool -i eth1
driver: e1000e
version: 3.2.6-k
firmware-version: 1.10-0
bus-info: 0000:06:00.0
supports-statistics: yes
supports-test: yes
supports-eeprom-access: yes
supports-register-dump: yes
supports-priv-flags: no
```

And for a front panel port:

```
$ ethtool -i sw1p1
driver: mlxsw_spectrum
version: 1.0
firmware-version: 13.400.116
bus-info: 0000:03:00.0
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: no
```

The example output above shows that the management port is using Intel's
`e1000e` driver while the front panel port is using Mellanox's `mlxsw_spectrum`
driver.

<a name="physid"/>
Physical Port Identification
----------------------------

<a name="udev"/>
### Using udev rules

Since kernel 4.7 it is possible to create `udev` rules that will rename the
software interfaces (port netdevs) corresponding to the front panel ports
according to the front panel numbering. To do so create the following rule
in `/etc/udev/rules.d/10-local.rules`:

```
SUBSYSTEM=="net", ACTION=="add", ATTR{phys_switch_id}=="<phys_switch_id>", \
	ATTR{phys_port_name}!="", NAME="sw1$attr{phys_port_name}"
```

Where `phys_switch_id` is the switch ID, which is a unique identifier within
the system that is common to all the front panel ports. It can be retrieved
using the `ip` utility:

```
$ ip link show dev sw1p1
35: sw1p1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop switchid e41d2d45a9c0 state DOWN mode DEFAULT group default qlen 1000
    link/ether e4:1d:2d:45:a9:fd brd ff:ff:ff:ff:ff:ff
```
In this case, the switch ID would be `e41d2d45a9c0`. The above rule will create
net devices named `sw1p1 ... sw1p{NUM PORTS}`.

For more information regrading the switch ID and port naming, please refer to
the kernel's [switchdev documentation][1].

<a name="ethtool"/>
### Using ethtool

It is possible to blink the LED next to a port using `ethtool` and therefore
identify the corresponding physical interface:

```
$ ethtool -p sw1p1
```

This command turns on the LED next to the port until explicitly turned off by
killing `ethtool`. It is possible to turn the LED on for a specified number of
seconds:

```
$ ethtool -p sw1p1 5
```

<a name="admin"/>
Port Adminstrative State
------------------------

After booting the switch or loading the driver the ports are all down. The
following command will change the _administrative_ state of the port to up:

```
$ ip link set dev sw1p5 up
```

However, the _operational_ state of the port will only change to up in case it
can negotiate the link with its partner. In which, this will be the output:

```
$ ip link show dev sw1p5
31: sw1p5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast switchid e41d2d45a9c0 state UP mode DEFAULT group default qlen 1000
    link/ether e4:1d:2d:45:a9:f5 brd ff:ff:ff:ff:ff:ff
```

To set the port down the following command can be used:

```
$ ip link set dev sw1p5 down
```

<a name="mtu"/>
Port MTU
--------

Setting the port MTU is done using the following command:

```
$ ip link set dev sw1p1 mtu 1400
```

The switch supports [jumbo frames][2], so values higher than 1500 can be used.

<a name="speed"/>
Port Speed
----------

Port speed settings are done via the `ethtool` utility. Assuming the port's
operational status is up, you can query its current speed:

```
$ ethtool sw1p5 | grep Speed
        Speed: 40000Mb/s
```

In this case the port's speed is 40Gb/s. To set a different speed:

```
$ ethtool -s sw1p5 speed 10000 autoneg off
```

This will set the port's speed to 10Gb/s. Assuming the administrative state of
the port is up, the above command will make the port go through link negotiation
again, by setting its administrative state down and then back up. However, the
port will only go up if its partner also supports the desired speed.

The command also disabled speed auto-negotiation by setting only one desired
speed. To allow the switch to go through link negotiation and choose the 
highest advertised speed, one can enable auto-negotiation by:

```
$ ethtool -s sw1p5 autoneg on
```

To query the port speed chosen after speed negotiation, use:

```
$ ethtool sw1p5 | grep Speed
        Speed: 40000Mb/s
```

<a name="stats"/>
Port Statistics
---------------

Two types of statistics exist for each port:
* Software
* Hardware

Software statistics account for packets trapped to the CPU or packets sent from
the CPU. Hardware statistics account for all the packets going through the port,
including those not trapped to CPU and those not originating from the CPU.

<a name="swstats"/>
### Software Statistics

The `ip` utility is used to query the port's software statistics:

```
$ ip -s link show dev sw1p5
31: sw1p5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast switchid e41d2d45a9c0 state UP mode DEFAULT group default qlen 1000
    link/ether e4:1d:2d:45:a9:f5 brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors  dropped overrun mcast
    136360     1868     0       1864    0       0
    TX: bytes  packets  errors  dropped carrier collsns
    776        8        0       0       0       0
```

<a name="hwstats"/>
### Hardware Statistics

`ethtool` is used to query the port's hardware statistics:

```
$ ethtool -S sw1p5
NIC statistics:
     a_frames_transmitted_ok: 8
     a_frames_received_ok: 1884
     a_frame_check_sequence_errors: 0
     a_alignment_errors: 0
     a_octets_transmitted_ok: 680
     a_octets_received_ok: 145228
     a_multicast_frames_xmitted_ok: 8
     a_broadcast_frames_xmitted_ok: 0
     a_multicast_frames_received_ok: 1884
     a_broadcast_frames_received_ok: 0
     a_in_range_length_errors: 0
     a_out_of_range_length_field: 0
     a_frame_too_long_errors: 0
     a_symbol_error_during_carrier: 0
     a_mac_control_frames_transmitted: 0
     a_mac_control_frames_received: 0
     a_unsupported_opcodes_received: 0
     a_pause_mac_ctrl_frames_received: 0
     a_pause_mac_ctrl_frames_xmitted: 0
```

<a name="hwstats_notes"/>
#### Notes

1. `a_frames_transmitted_ok`: Includes PAUSE frames transmitted by the port.
Applies for `a_octets_transmitted_ok` as well.
2. `a_frames_received_ok`: Includes packets that were later discarded due to
insufficient space in the port's headroom or not admitted to the switch's shared
buffer. Applies for `a_octets_received_ok` as well.
3. `a_pause_mac_ctrl_frames_received`: Includes both PAUSE and PFC frames.
Applies for `a_pause_mac_ctrl_frames_xmitted` as well.

<a name="reset_stats"/>
### Resetting Statistics

The port's statistics are never reset while the driver is loaded. They can only
be reset by removing and inserting the driver.

However, it is possible to see the difference in the software statistics using
`iproute2`'s `ifstat` utility. When executed it shows difference between the
last and the current call:

```
$ ifstat sw1p5
#kernel
Interface        RX Pkts/Rate    TX Pkts/Rate    RX Data/Rate    TX Data/Rate
                 RX Errs/Drop    TX Errs/Drop    RX Over/Rate    TX Coll/Rate
sw1p5                  1 0             1 0            98 0           114 0
                       0 0             0 0             0 0             0 0

(... some time passes ...)

$ ifstat sw1p5
#kernel
Interface        RX Pkts/Rate    TX Pkts/Rate    RX Data/Rate    TX Data/Rate
                 RX Errs/Drop    TX Errs/Drop    RX Over/Rate    TX Coll/Rate
sw1p5                  9 0             9 0           882 0          1026 0
                       0 0             0 0             0 0             0 0
```

<a name="portsplit"/>
Port Splitting
--------------

Since kernel 4.6 it is possible to split and unsplit the front panel ports using
the `devlink` utility, which is part of the `iproute2` package. Note that the
`devlink` utility is available in `iproute2` since version 4.6.0.

<a name="splitting"/>
### Splitting

The following command will split the first front panel port into 4 ports:

```
$ devlink port split pci/0000:03:00.0/61 count 4
```

Where `pci/0000:03:00.0/61` is the `DEV/PORT_INDEX` handle used by `devlink` and
can be retrieved using `devlink port show`:

```
$ devlink port show
...
pci/0000:03:00.0/61: type eth netdev sw1p1
...
```

Assuming the previously described `udev` rule is used, the following net devices
will be created:

```
$ devlink port show
...
pci/0000:03:00.0/61: type eth netdev sw1p1s0 split_group 0
pci/0000:03:00.0/62: type eth netdev sw1p1s1 split_group 0
pci/0000:03:00.0/63: type eth netdev sw1p1s2 split_group 0
pci/0000:03:00.0/64: type eth netdev sw1p1s3 split_group 0
...
```

And `sw1p1` will disappear.

**Note:** In Spectrum switches, splitting a port by four will disable the
adjacent port in the front panel column, so in the above case both `sw1p1` and
`sw1p2` will disappear.

<a name="unsplitting"/>
### Unsplitting

The following command will unsplit the previously split `sw1p1` port:

```
$ devlink port unsplit pci/0000:03:00.0/62
```

The `DEV/PORT_INDEX` handle of any of the split ports can be used when
unsplitting. The `unsplit` command will re-spawn both previously present front
panel ports: `sw1p1` and `sw1p2`.

<a name="resources"/>
Further Resources
-----------------

1. [SN2700/SN2400 Hardware User Manual (PDF)][3]
2. man ethtool
3. [Writing udev rules](http://www.reactivated.net/writing_udev_rules.html)
4. man ip
5. man devlink
6. man devlink-dev
7. man devlink-port

[1]: https://www.kernel.org/doc/Documentation/networking/switchdev.txt
[2]: https://en.wikipedia.org/wiki/Jumbo_frame
[3]: http://www.mellanox.com/related-docs/user_manuals/1U_HW_UM_SN2700_SN2410.pdf
