##### Table of Contents
1. [Port Mirroring](#port-mirroring)
2. [Port Mirroring Configuration](#port-mirroring-configuration)
    1. [Adding a Port Mirroring Entry](#adding-a-port-mirroring-entry)
    2. [Listing Current Mirroring Entries](#listing-current-mirroring-entries)
    3. [Deleting a Port Mirroring Entry](#deleting-a-port-mirroring-entry)
3. [Further Resources](#further-resources)

Port Mirroring
--------------

Port mirroring enables the mirroring of any packet going through a
physical switch port (ingress or egress) to a different switch port.

Beginning with kernel 4.8, it has become possible to mirror packets from one
switch port to another using `tc` and the `matchall` classifier. 

Mirroring between a switch port and a management port is not supported.

Port Mirroring Configuration
----------------------------

#### Adding a Port Mirroring Entry

Before configuring mirroring from `sw1p1` to `sw1p2`, the user must first create
the queueing disciplines (qdiscs) to which the `matchall` classifier will be
attached.

**Note:** Mirroring is supported only between two physical switch ports.
It is not supported for virtual devices (e.g. bridge, bond, VLAN) or
the management port.

A `clsact` qdisc can support mirroring of either ingress or egress traffic
(or both) to another port. 

To add such a qdisc to `sw1p1` run:

```
$ tc qdisc add dev sw1p1 clsact
```

To enable mirroring, attach the `matchall` classifier with action `mirred`
to qdisc of `sw1p1`, specify whether to mirror ingress/egress, and specify
`sw1p2` as the destination port:

```
$ tc filter add dev sw1p1 (ingress|egress)	\
        matchall skip_sw                        \
        action mirred egress mirror             \
        dev sw1p2
```

The `skip_sw` flag indicates that mirroring should only take place in the
hardware. Therefore, packets going via slow path will only be mirrored
once.

It is possible to add more than one mirror target.

**Note:** Prior to kernel 4.14, an egress (e.g prio) or ingress qdiscs 
were required for mirroring. Adding those for `sw1p1` was done by
running:

```
$ tc qdisc add dev sw1p1 handle ffff: ingress
$ tc qdisc add dev sw1p1 handle 1: root prio
```

And attaching the `matchall` classifier was done for ingress:

```
$ tc filter add dev sw1p1 parent ffff:		\
        matchall skip_sw                        \
        action mirred egress mirror             \
        dev sw1p2
```

And for egress:

```
$ tc filter add dev sw1p1 parent 1:				\
        matchall skip_sw                        \
        action mirred egress mirror             \
        dev sw1p2
```

#### Listing Current Mirroring Entries

To list all current ingress mirrors on `sw1p1`, run:

```
$ tc filter show dev sw1p1 ingress
```

And to list all egress mirrors, run:

```
$ tc filter show dev sw1p1
```

#### Deleting a Port Mirroring Entry

To delete a port mirroring entry, run:

```
$ tc filter del dev sw1p1 pref <pref>
```

Where `pref` is the ID of the port mirroring entry to delete, which can
be found by [listing](#listing-current-mirroring-entries) the current
mirroring entries.

Further Resources
-----------------

1. man tc
2. man tc-matchall
3. [QoS in Linux with TC and Filters][1] by Phil Sutter (part of `iproute`
documentation)

[1]: https://github.com/Mellanox/mlxsw/wiki/tc-filters.pdf
