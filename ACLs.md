##### Table of Contents
1. [TC flower](#tc-flower)
    1. [Supported Keys](#supported-keys)
    2. [Supported Actions](#supported-actions)
    3. [Example Usage](#example-usage)
2. [Further Resources](#further-resources)

TC flower
---------

It is possible to offload TC flower rules with limited set of keys and
actions to netdevs which represent `mlxsw` ports.

Before configuring match rules on `enp3s0np1`, one must first create the
queueing disciplines (qdiscs) to which the `flower` classifier will be
attached.

**Note:** Offloading is not yet supported for soft-netdevs (e.g., bridge,
bond, vlan) or the management port.

**Note:** Offloading is for now only supported for netdevs which are
bridged or have IPv4 address assigned.

In order to prepare for addition of ingress flower rules, add the ingress
qdisc to `enp3s0np1`, run:

```
$ tc qdisc add dev enp3s0np1 handle ffff: ingress
```

And for egress, run:

```
$ tc qdisc add dev enp3s0np1 handle 1: root prio
```

#### Supported Keys

* protocol (ethertype)
* src_mac
* dst_mac
* src_ip (both IPv4 and IPv6)
* dst_ip (both IPv4 and IPv6)
* ip_proto ("tcp" and "udp")
* src_port
* dst_port
* vlan_prio
* vlan_id

**Note:** Packets that arrive without 802.1q TCI or only priority-tagged are assigned bridge PVID by
the hardware.  Thus a flower match on vlan_id of PVID will match untagged packets as well.

#### Supported Actions

* action drop
* mirred egress redirect (forward)
* action vlan modify

**Note:** Packets that arrive without 802.1q TCI or only priority-tagged are assigned bridge PVID by
the hardware.  Thus a "vlan modify" to a non-PVID tag apparently pushes a VLAN tag on such packet,
and likewise "vlan modify" to a PVID tag pops it.  That's unlike the software pipeline, where "vlan
modify" is only meaningful on packets that already are 802.1q-tagged.

#### Example Usage

```
$ tc filter add dev enp3s0np1 parent ffff: protocol ipv6 pref 2 flower skip_sw src_ip fe01::1 action drop
```

This adds a rule with priority `2` matching every IPv6 packet with source
address `fe01::1`. Selected action is `drop`. Note the `skip_sw` keyword that
instructs TC to skip the insertion of the rule to the kernel's datapath,
only in HW. If this keyword is omitted, the rule will be inserted
in both kernel and HW.

To see the list of inserted rules, run:

```
$ tc filter show dev enp3s0np1 root
```

In order to observe the following statistics:

* Packets
* Bytes
* Last used time

Which are maintained on a per rule basis, add the `-s` flag:

```
$ tc -s filter show dev enp3s0np1 root
```

##### More Examples

```
$ tc filter add dev enp3s0np1 parent ffff: protocol ip pref 20 flower skip_sw dst_mac f4:52:14:10:df:92 action mirred egress redirect dev enp3s0np19
$ tc filter add dev enp3s0np1 parent ffff: protocol ipv6 pref 10 flower skip_sw dst_ip fe01::3 ip_proto tcp dst_port 3333 action drop
$ tc filter add dev enp3s0np1 parent ffff: protocol 802.1q flower vlan_id 95 skip_sw action drop
$ tc filter add dev enp3s0np1 parent ffff: protocol all flower action vlan modify id 85
```

Further Resources
-----------------

1. man tc
2. man tc-flower
3. [QoS in Linux with TC and Filters][1] by Phil Sutter (part of `iproute`
documentation)

[1]: https://github.com/Mellanox/mlxsw/wiki/tc-filters.pdf
