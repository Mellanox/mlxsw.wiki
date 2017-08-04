##### Table of Contents
1. [VLAN-aware and VLAN-unaware Bridges](#vlan-aware-and-vlan-unaware-bridges)
2. [Bridge Device Configuration](#bridge-device-configuration)
    1. [VLAN-aware Configuration](#vlan-aware-configuration)
3. [VLAN Devices](#vlan-devices)
4. [Bridge Membership](#bridge-membership)
    1. [VLAN-aware Bridge](#vlan-aware-bridge)
        1. [VLAN Configuration](#vlan-configuration)
    2. [VLAN-unaware Bridge](#vlan-unaware-bridge)
5. [Bridge Port Configuration](#bridge-port-configuration)
6. [Forwarding Database Configuration](#forwarding-database-configuration)
7. [Multicast Database Configuration](#multicast-database-configuration)
    1. [Multicast Querier](#multicast-querier)
8. [Spanning Tree Protocol Configuration](#spanning-tree-protocol-configuration)
9. [Further Resources](#further-resources)

VLAN-aware and VLAN-unaware Bridges
-----------------------------------

The [IEEE 802.1Q standard][1] defines two types of bridges:
* VLAN-unaware bridge: A bridge that does not recognize VLAN-tagged frames.
* VLAN-aware bridge: A bridge that recognizes frames with a VLAN tag and can
insert or remove tag headers.

The Linux bridge is by default a VLAN-unaware bridge, but it can be
configured to VLAN-aware as described in the [VLAN-aware Configuration
section](#vlan-aware-configuration).

Bridge Device Configuration
---------------------------

A bridge may be created using the following command:

```
$ ip link add name br0 type bridge
```

By default, the bridge is VLAN-unaware (indicated by `vlan_filtering` being set
to `0`:

```
$ ip -d link show dev br0
69: br0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 2a:35:40:96:db:d8 brd ff:ff:ff:ff:ff:ff promiscuity 0 
    bridge forward_delay 1500 hello_time 200 max_age 2000 ageing_time 30000 stp_state 0 priority 32768 vlan_filtering 0 vlan_protocol 802.1Q addrgenmode eui64 
```

The default aging time is 300 seconds. To change the aging time to 10 seconds,
run:

```
$ ip link set dev br0 type bridge ageing_time 1000
```

Aging time range: 10 - 1,000,000 seconds.

**Note:** The aging time in seconds is the value entered divided by 100.
Therefore, in the example above 1000/100=10 seconds.

To delete a bridge device, run:

```
$ ip link del dev br0
```

#### VLAN-aware Configuration

The following command makes `br0` VLAN-aware:

```
$ ip link set dev br0 type bridge vlan_filtering 1
```

VLAN Devices
------------

VLAN devices are soft interfaces that can be set up on top of front panel ports.
Any traffic going in through the port with the VLAN device's VLAN is
directed to the VLAN device instead of the port netdev. Similarly, any packet
transmitted through the VLAN device carries the appropriate VLAN tag.

To configure a VLAN device on top of a front panel port, run:

```
$ ip link add link sw1p5 name sw1p5.10 type vlan id 10
```

The VLAN device can only go up if the administrative state of the underlying
device (the real device) is up:

```
$ ip link set dev sw1p5.10 up
RTNETLINK answers: Network is down
$ ip link set dev sw1p5 up
$ ip link set dev sw1p5.10 up
```

To delete a VLAN device, run:

```
$ ip link del dev sw1p5.10
```

Bridge Membership
-----------------

To add a net device to a bridge (enslaving), run:

```
$ ip link set dev DEV master BRDEV
```

Similarly, to remove a net device from a bridge, run:

```
$ ip link set dev DEV nomaster
```

And to make the bridge functional, run:

```
$ ip link set dev BRDEV up
```

##### VLAN-aware Bridge

Port netdevs can only be enslaved to a VLAN-aware bridge. Trying to enslave
`sw1p5` to `br0` while `vlan_filtering` is set to `0` results in an error.

```
$ ip link set dev sw1p5 master br0
RTNETLINK answers: Invalid argument
```

To enslave `sw1p5` and `sw1p6` to `br0`, run:

```
$ ip link set dev br0 type bridge vlan_filtering 1
$ ip link set dev sw1p5 master br0
$ ip link set dev sw1p6 master br0
```

Accordingly, trying to set `vlan_filtering` to `0` while port netdevs are
enslaved to it generates an error:

```
$ ip link set dev br0 type bridge vlan_filtering 0
RTNETLINK answers: Invalid argument
```

The `mlxsw_spectrum` driver currently supports only one VLAN-aware bridge.
Trying to enslave `sw1p7` to a different bridge is forbidden.

```
$ ip link add name br1 type bridge
$ ip link set dev br1 type bridge vlan_filtering 1
$ ip link set dev sw1p7 master br1
RTNETLINK answers: Operation not permitted
```

**Note:** Adding a non-switch port (e.g. The management port) to a bridge with
switch ports is not supported.

###### VLAN Configuration

By default only the port VID (PVID) is allowed to ingress through any bridge
port.

```
$ bridge vlan show dev sw1p5
port    vlan ids
sw1p5    1 PVID Egress Untagged

sw1p5    1 PVID Egress Untagged
```

The first line is the configuration present on the software bridge, while the
second one is the one present in hardware. Ideally, both should be identical.

The `PVID` flag indicates that VLAN `1` is the PVID VLAN, which means any
untagged packet coming through this bridge port gets tagged with VID `1`.

Similarly, the `Egress Untagged` flag causes packets going out of the bridge
port with VID `1` to be untagged at egress.

To allow another VLAN (VID `20`) to ingress the bridge through `sw1p5`, run:

```
$ bridge vlan add vid 20 dev sw1p5
$ bridge vlan show dev sw1p5
port    vlan ids
sw1p5    1 PVID Egress Untagged
         20

sw1p5    1 PVID Egress Untagged
         20
```

To allow packets with VID `20` to be bridged between `sw1p5` and `sw1p6`, VID
`20` needs to be configured on `sw1p6` as well. Run:

```
$ bridge vlan add vid 20 dev sw1p6 untagged
```

The above command also specifies the `untagged` flag which sets the
`Egress Untagged` flag for VID `20`. To toggle it off, run:

```
$ bridge vlan add vid 20 dev sw1p6
```

To change the PVID the `pvid` flag can be used.

```
$ bridge vlan add vid 20 dev sw1p5 pvid
$ bridge vlan show dev sw1p5
port    vlan ids
sw1p5    1 Egress Untagged
         20 PVID

sw1p5    1 Egress Untagged
         20 PVID
```

The `PVID` flag is removed from VID `1`, as there can only be one `PVID` per
bridge port.

Removing the `PVID` flag entirely from the bridge port prevents untagged
packets from entering the bridge through the port.

```
$ bridge vlan add vid 20 dev sw1p5
$ bridge vlan show dev sw1p5
port    vlan ids
sw1p5    1 Egress Untagged
         20

sw1p5    1 Egress Untagged
         20
```

##### VLAN-unaware Bridge

Unlike the VLAN-aware bridge it is possible to create multiple VLAN-unaware
bridges and use them to bridge VLAN devices. This can be used, for example, to
bridge two VLAN devices with different VIDs.

```
$ ip link add link sw1p5 name sw1p5.30 type vlan id 30
$ ip link add link sw1p6 name sw1p6.40 type vlan id 40
$ ip link add name br1 type bridge
$ ip link set dev sw1p5.30 master br1
$ ip link set dev sw1p6.40 master br1
```

**Note:** Configuring two VLAN devices on the same physical port to be members
in the same bridge is forbidden and will fail.

**Note:** Despite the fact that multiple bridges can be configured, only one
aging time can be configured in the ASIC. The last one configured is used.

Bridge Port Configuration
-------------------------

The following bridge port attributes can be configured regardless of the bridge
device's `vlan_filtering` value (taken from `man bridge`):

* Learning: Controls whether a given port learns MAC addresses from
received traffic or not. By default this flag is on.
* Learning sync: Controls whether a given port syncs MAC addresses
learned on device port to bridge FDB. By default this flag is on.
* Flooding: Controls whether a given port floods unicast traffic for
which there is no FDB entry. By default this flag is on.

To toggle off all of the above attributes, run:

```
$ bridge link set dev sw1p5 learning off learning_sync off flood off self
```

By default, whenever using the `bridge` command, the `master` flag is set, but in
this case the `self` flag is used which indicates that the
configured settings should be set on the specified device instead of the
software bridge.

Forwarding Database Configuration
---------------------------------

Assume we have the following configuration:

```
      sw1p5    1 PVID Egress Untagged            sw1p6    1 PVID Egress Untagged
               10                           br0           10
                                         +------+
                        +----------------+switch+-----------------+
                        |                +------+                 |
                        |                                         |
                        |                                         |
                        |                                         |
                        |                                         |
                        |                                         |
                        |                                         |
           +------------------------+                +------------------------+
           |          HostA         |                |          HostB         |
           | MAC: e4:1d:2d:16:30:91 |                | MAC: e4:1d:2d:0a:56:b1 |
           +------------------------+                +------------------------+
```

And that both hosts are communicating using both of the configured VLANs. To
dump the FDB per port, run:

```
$ bridge fdb show brport sw1p5
e4:1d:2d:45:a9:f5 vlan 1 master br0 permanent
e4:1d:2d:16:30:91 vlan 10 master br0 offload 
e4:1d:2d:45:a9:f5 vlan 10 master br0 permanent
e4:1d:2d:16:30:91 vlan 1 master br0 offload 
e4:1d:2d:45:a9:f5 master br0 permanent
e4:1d:2d:16:30:91 vlan 10 self 
e4:1d:2d:16:30:91 vlan 1 self 
```

Or per bridge:

```
$ bridge fdb show br br0
e4:1d:2d:45:a9:f5 dev sw1p5 vlan 1 master br0 permanent
e4:1d:2d:16:30:91 dev sw1p5 vlan 10 master br0 offload 
e4:1d:2d:45:a9:f5 dev sw1p5 vlan 10 master br0 permanent
e4:1d:2d:16:30:91 dev sw1p5 vlan 1 master br0 offload 
e4:1d:2d:45:a9:f5 dev sw1p5 master br0 permanent
e4:1d:2d:16:30:91 dev sw1p5 vlan 10 self 
e4:1d:2d:16:30:91 dev sw1p5 vlan 1 self 
e4:1d:2d:0a:56:b1 dev sw1p6 vlan 1 master br0 offload 
e4:1d:2d:45:a9:f7 dev sw1p6 vlan 1 master br0 permanent
e4:1d:2d:0a:56:b1 dev sw1p6 vlan 10 master br0 offload 
e4:1d:2d:45:a9:f7 dev sw1p6 vlan 10 master br0 permanent
e4:1d:2d:45:a9:f7 dev sw1p6 master br0 permanent
e4:1d:2d:0a:56:b1 dev sw1p6 vlan 1 self 
e4:1d:2d:0a:56:b1 dev sw1p6 vlan 10 self 
33:33:00:00:00:01 dev br0 self permanent
01:00:5e:00:00:01 dev br0 self permanent
33:33:ff:26:0c:50 dev br0 self permanent
```

The entries marked with the `self` flag are entries that are present in the
ASIC's FDB. Entries marked with the `offload` flag are those present in the software
bridge's FDB but were learned by the ASIC. Unless `learning_sync` is set to
`0`, then the `self` and `offload` entries should be identical.

According to the configured aging time the entries become aged-out and removed
from both the hardware and software FDB.

To manually add a static FDB entry, run:

```
$ bridge fdb add aa:bb:cc:dd:ee:ff dev sw1p5 self vlan 1
```

And to delete it, run:

```
$ bridge fdb del aa:bb:cc:dd:ee:ff dev sw1p5 self vlan 1
```

Multicast Database Configuration
--------------------------------

On each host connected to the switch, you may add a new route for the multicast
traffic. Run:

```
hostA$ ip route add 224.0.0.0/4 dev <dev>
hostB$ ip route add 224.0.0.0/4 dev <dev>
```

Test multicast traffic using `iperf`. Run:

```
hostA$ iperf -s -B 239.255.1.3 -u -f m -i 1
------------------------------------------------------------
Server listening on UDP port 5001
Binding to local address 239.255.1.3
Joining multicast group  239.255.1.3
Receiving 1470 byte datagrams
UDP buffer size: 0.20 MByte (default)
------------------------------------------------------------

hostB$ iperf -c 239.255.1.3 -u -f m -i 1 -b <speed>
```

To dump the MDB on the switch, run:

```
$ bridge mdb show
dev br0 port sw1p6 grp 239.255.1.3 temp vid 1
```

Multicast bridging is enabled by default. To disable it, run:

```
$ ip link set dev <brdev> type bridge mcast_snooping 0
```

To change the maximum number of supported MDB entries, run:

```
$ ip link set dev <brdev> type bridge mcast_hash_max 8192
```

**Note:** The max hash value must be a power of 2 (e.g. 128, 256), with the
maximum being 8192.

#### Multicast Querier

As explained in the previous section, multicast is enabled in the Linux
bridge by default. It is therefore important that a multicast querier
will be present on the network.

If a querier is not available on the network, it is possible to
configure the Linux bridge to act as a multicast querier:

```
$ ip link set dev <brdev> type bridge mcast_querier 1
```

IGMP queries are sent with source IP 0.0.0.0 by default, but it is
possible to send queries using the bridge's IP address instead:

```
$ ip link set dev <brdev> type bridge mcast_query_use_ifaddr 1
```

In IPv6 environments, it is especially important to have a querier
present on the network where MLD snooping is performed. In case MLD
queries are not sent, MDB records for [Solicited-Node multicast
addresses][2] will expire and neighbour discovery will fail.

**Note:** In case the bridge is VLAN-aware, only untagged general
queries will be sent.

Spanning Tree Protocol Configuration
------------------------------------

In order to activate STP on a bridge, run:

```
$ ip link set dev BRDEV type bridge stp_state 1
```

**Note:** STP is disabled by default. STP must be enabled before
enabling the bridge netdev.

Further Resources
-----------------

1. man bridge
2. man ip

[1]: https://en.wikipedia.org/wiki/IEEE_802.1Q
[2]: https://en.wikipedia.org/wiki/Solicited-node_multicast_address
