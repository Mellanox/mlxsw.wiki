##### Table of Contents
1. [Port Mirroring](#port_mirroring)
2. [Port Mirroring Configuration](#port_mirroring_conf)
  1. [Adding a Port Mirroring Entry](#port_mirroring_create)
  2. [Listing Current Mirroring Entries](#port_mirroring_list)
  3. [Deleting a Port Mirroring Entry](#port_mirroring_create)
4. [Further Resources](#resources)

<a name="port_mirroring"/>
Port Mirroring
--------------

Port mirroring enables the mirroring of any packet going through a
physical switch port (ingress or egress) to a different switch port.

Since kernel 4.8 it's possible to mirror packets from one switch port to another
using `tc` and the `matchall` classifier. Mirroring between a switch port and
the management port isn't supported.

<a name="port_mirroring_conf"/>
Port Mirroring Configuration
----------------------------

<a name="port_mirroring_create"/>
#### Adding a Port Mirroring Entry

Before configuring mirroring from `sw1p1` to `sw1p2`, one must first create the
queueing disciplines (qdiscs) to which the `matchall` classifier will be
attached to.

**Note:** Mirroring is supported only between two physical switch ports.
It is not supported for virtual devices (e.g., bridge, bond, vlan) or
the management port.

For ingress mirroring, add the ingress qdisc to `sw1p1`, run:

```
$ tc qdisc add dev sw1p1 handle ffff: ingress
```

And for egress mirroring:

```
$ tc qdisc add dev sw1p1 handle 1: root prio
```

To enable ingress mirroring, attach the `matchall` classifier with action
`mirred` to the ingress qdisc of `sw1p1` and specify `sw1p2` as the destination
port:

```
$ tc filter add dev sw1p1 parent ffff:			\
        matchall skip_sw                        \
        action mirred egress mirror             \
        dev sw1p2
```

And to mirror packets egressing through `sw1p1` to `sw1p2`, run:

```
$ tc filter add dev sw1p1 parent 1:				\
        matchall skip_sw                        \
        action mirred egress mirror             \
        dev sw1p2
```

The `skip_sw` flag indicates that mirroring should only take place in hardware.
Therefore, packets going via slow path will only be mirrored once.

It's possible to add more than one mirror target, in which case the original
qdiscs can be used.

<a name="port_mirroring_list"/>
#### Listing Current Mirroring Entries

To list all current ingress mirrors on `sw1p1`, run:

```
$ tc filter show dev sw1p1 ingress
```

And to list all egress mirrors, run:

```
$ tc filter show dev sw1p1
```

<a name="port_mirroring_del"/>
#### Deleting a Port Mirroring Entry

To delete a port mirroring entry, run:

```
$ tc filter del dev sw1p1 pref <pref>
```

Where `pref` is the ID of the port mirroring entry to delete, which can be found
by [listing](#port_mirroring_list) the current mirroring entries.

<a name="resources"/>
Further Resources
-----------------

1. man tc
2. man tc-matchall
3. [QoS in Linux with TC and Filters][1] by Phil Sutter (part of `iproute`
documentation)

[1]: https://github.com/Mellanox/mlxsw/wiki/tc-filters.pdf
