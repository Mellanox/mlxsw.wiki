##### Table of Contents
1. [Motivation](#motivation)
2. [mlxsw](#mlxsw)
  1. [Features by Version](#features)
  2. [Known Issues](#issues)

<a name="motivation"/>
Motivation
----------

switchdev is an infrastructure in the Linux kernel which facilitates the
offloading of the kernel's forwarding plane to capable ASICs.

The motivation behind switchdev is to allow users and developers to utilize
current ASICs by using a standardized and well-known API exposed by the Linux
kernel, instead of relying on proprietary APIs implemented in binary user space
blobs.

By using the Linux kernel to configure the hardware a user can use the same
well-known and familiar tools to configure both his servers and switches. Sole
difference would be the performance gained by offloading the kernel's forwarding
plane to the switch's ASIC.

```
switch$ ip link add name br0 type bridge
switch$ ip link set dev br0 type bridge vlan_filtering 1
switch$ ip link set dev sw1p1 master br0
switch$ ip link set dev sw1p2 master br0
switch$ ip link set dev br0 up

hostA$ iperf –s –i1
hostB$ iperf -c hostA -i1 -P 8
------------------------------------------------------------
Client connecting to 192.168.1.1, TCP port 5001
TCP window size: 85.0 KByte (default)
------------------------------------------------------------
...
[SUM]  1.0- 2.0 sec  10.5 GBytes  90.6 Gbits/sec
```

For more information about switchdev please refer to the kernel's
[switchdev documentation][1].

<a name="mlxsw"/>
mlxsw
-----
Mellanox is the first hardware vendor to use the switchdev API to offload the
kernel's forwarding plane to a real ASIC. Mellanox current switchdev-based
solution is focused on the 100Gb/s Spectrum ASIC switches
([SN2000 Series][2]).

The above is achieved using an [upstream driver][3] in the Linux kernel. A
user can simply buy a switch, install Linux on it like any other server and
benefit from the underlying hardware.

<a name="features"/>
#### Features by Version

| Kernel Version |                                                          			 |
|:--------------:|:----------------------------------------------------------------------|
| 4.3            | SwitchX-2 driver submission. Slow path only. Not in active development|
| 4.4		     | Spectrum driver submission. VLAN-aware bridge offload                 |
| 4.5			 | LAG and VLAN-unaware bridges							                 |
| 4.6			 | devlink infrastructure and port splitter							     |
| 4.7			 | Quality of Service: DCB and shared buffers							 |

<a name="issues"/>
#### Known Issues

A list of currently known issues that will be solved in the future:

1. Upper devices of LAG device should only be configured after LAG was populated
with ports.
2. Splitting front panel ports at the lower row by four fails.


[1]: https://www.kernel.org/doc/Documentation/networking/switchdev.txt
[2]: http://www.mellanox.com/page/products_dyn?product_family=251&mtag=sn2000
[3]: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/mellanox/mlxsw
