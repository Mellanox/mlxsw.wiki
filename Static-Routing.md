##### Table of Contents
1. [Basic Settings](#basic_settings)
2. [Router Interfaces](#router_interfaces)
  1. [Bridge Layer 3 Configuration](#bridge_l3)
3. [Nexthop Routes](#nexthop_routes)
4. [Neighbours](#neighbours)
5. [ECMP Routes](#ecmp_routes)
6. [Abort Mechanism](#abort_mechanism)
7. [Further Resources](#resources)

<a name="basic_settings"/>
Basic Settings
--------------

In order for routing to work on a Linux system, forwarding has to be enabled.
To check if forwarding is enabled, run:

```
$ sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 0
```

In this case, IPv4 forwarding is disabled. To enable it, run:

```
$ sysctl -w net.ipv4.ip_forward=1
net.ipv4.ip_forward = 1
```

To enable it permanently across reboots, run:

```
$ echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/forward.conf
```

In a similar way, the other [IP sysctls][1] can be adjusted. For example,
the maximum number of neighbour entries can be adjusted via
`net.ipv4.neigh.default.gc_thresh3`.

<a name="router_interfaces"/>
Router Interfaces
-----------------

Whenever an IP address is assigned to a port netdevice or one of its uppers
(e.g. bridge, team, VLAN), a router interface is automatically created in the
hardware. In the following example, two router interfaces are created, one for
`sw1p1` and one for `sw1p2`:

```
$ ip addr add 192.168.0.1/24 dev sw1p1
$ ip link set dev sw1p1 up
$ ip addr add 192.168.1.1/24 dev sw1p2
$ ip link set dev sw1p2 up
```

For each address and its broadcast and network addresses, traps are inserted
into hardware which cause the appropriate packets to be delivered to the kernel.

<a name="bridge_l3"/>
#### Bridge Layer 3 Configuration

As previously stated, it's possible to create router interfaces on top
of bridge netdevs by assigning them an IP address. In the case of the
VLAN-aware bridge, a router interface can be created for each of its
upper VLAN devices.

To create a router interface for the bridge netdev itself, run:

```
$ ip link add name br0 type bridge vlan_filtering 1
...
$ ip addr add 192.168.0.1/24 dev br0
```

And for one of its upper VLAN devices, run:

```
$ ip link add link br0 name br0.10 type vlan id 10
$ bridge vlan add dev br0 vid 10 self
$ ip addr add 192.168.1.1/24 dev br0.10
```

<a name="nexthop_routes"/>
Nexthop Routes
--------------

Once the router interface is created, it's possible to add routes:

```
$ ip route add 192.168.2.0/24 via 192.168.0.2 dev sw1p1
$ ip route add 192.168.3.0/24 via 192.168.1.2 dev sw1p2
```

To list the routes, run:

```
$ ip route
192.168.0.0/24 dev sw1p1  proto kernel  scope link  src 192.168.0.1 offload
192.168.1.0/24 dev sw1p1  proto kernel  scope link  src 192.168.1.1 offload
192.168.2.0/24 via 192.168.0.2 dev sw1p1 offload
192.168.3.0/24 via 192.168.1.2 dev sw1p2 offload
```

The `offload` flag indicates that the route is offloaded to hardware.

<a name="neighbours"/>
Neighbours
----------

A neighbour entry is created for each nexthop. To list the neighbour entries,
run:

```
$ ip neigh
192.168.0.2 dev sw1p1  INCOMPLETE
192.168.1.2 dev sw1p2  INCOMPLETE
```

After neighbour discovery takes place, the output changes:

```
$ ip neigh
192.168.0.2 dev sw1p1 52:54:00:aa:bb:01 REACHABLE
192.168.1.2 dev sw1p2 52:54:00:aa:bb:02 REACHABLE
```

<a name="ecmp_routes"/>
ECMP Routes
-----------

To add routes with multiple nexthops, run:

```
$ ip route add 192.168.5.0/24 nexthop via 192.168.0.2 dev sw1p1 weight 1 nexthop via 192.168.1.1 dev sw1p1 weight 1
```

**Note:** Currently, maximum number of supported nexthops in `mlxsw_spectrum` driver is 32.

**Note:** Currently, the `weight` values are ignored in `mlxsw_spectrum` driver.

<a name="abort_mechanism"/>
Abort Mechanism
---------------

It is possible that insertion of a prefix route into the hardware will fail.
The reason might be the maximal capacity has been reached, missing feature, etc.
In that case the `abort` mechanism is initiated in kernel. That leads to removal
of all routes from hardware resulting in processing all the packets in kernel.

**Note** Currently, this process irreversible. One has to reboot the system
to re-enable routes offloading to hardware.

**Note** There is a constant discussion going on in order to fix the `abort`
mechanism and make the behaviour more sane for the end user.

<a name="resources"/>
Further Resources
-----------------

Please refer to [Routing intro][2] in order to get essential information
about routing setup in Linux.

1. man ip

[1]: https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt
[2]: http://linux-ip.net/html/routing-intro.html
