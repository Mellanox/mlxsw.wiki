##### Table of Contents

1. [Introduction](#introduction)
    1. [Topology](#topology)
2. [Overlay Configuration](#overlay-configuration)
3. [Tunnel Configuration](#tunnel-configuration)
    1. [Flat Configuration](#flat-configuration)
    2. [Hierarchical Configuration](#hierarchical-configuration)
4. [Features and Limitations](#features-and-limitations)
5. [Further Resources](#further-resources)

Introduction
------------

Since L3 tunneling is fundamentally a routing technology, the switch where
tunnels should to be configured needs to have routing enabled.
See [[Static Routing]] for more details.

#### Topology

In abstract, the reason for an IP-in-IP tunnel is to connect two IP networks
separated by another IP network. In the example here, the two domains to be
connected are represented by two hosts with arbitrarily-chosen addresses
192.168.1.33 resp. 192.168.2.33. The two hosts are each connected to a tunnel
endpoint, addressed 1.2.3.4/31, that wraps up the host traffic and delivers it
through a tunnel to the other endpoint. The encapsulated traffic travels over a
transport network, here addressed 192.168.99.0/24.

In tunneling parlance, the traffic flowing between the two separated IP domains
is called overlay traffic, and correspondingly the network where it flows
overlay network. The encapsulated traffic on the other hand is called underlay
traffic, and the network where it flows underlay network.

```
+--------------+         +--------------+
|              |         |              |
|     host     |         |     host     |
|              |         |              |
| 192.168.1.33 |         | 192.168.2.33 |
|      +       |         |      +       |
|      |       |         |      |       |
+--------------+         +--------------+
       |                        |
+--------------+         +--------------+
|      |       |         |      |       |
|      +       |         |      +       |   Overlay
| 192.168.1.1  |         | 192.168.2.1  | - - - - - -
|              |         |              |   Underlay
|    switch    |         |    switch    |
|              |         |              |
|   1.2.3.4    |         |   1.2.3.5    |
|      +       |         |      +       |
|      |       |         |      |       |
| 192.168.99.1 |         | 192.168.99.2 |
|      +       |         |      +       |
|     | |      |         |     | |      |
+--------------+         +--------------+
      | |______________________| |
      '--------------------------'
```

The switch, as a tunneling gateway, naturally handles both overlay and underlay
traffic. Both can be in the same VRF (possibly the default one), or each can be
in a different VRF. See below for details of each of these configurations.

To set up a tunnel, a tunnel device needs to be created, and a route directing
traffic to that tunnel added. Currently only GRE netdevices are supported, and
of those only a subset of possible configurations. See
[below](#features-and-limitations) for the list of constraints that the tunnel
needs to satisfy to be offloaded.

Overlay Configuration
---------------------

First, set up connection to local overlay network and route for tunneling of
traffic destined for the remote overlay network (here, 192.168.2.0/24):

```
host $ ip link set dev eth0 up
host $ ip address add dev eth0 192.168.1.33/24
host $ ip route add 192.168.2.0/24 via 192.168.1.1
```

On the switch, set up the overlay interface accordingly:

```
sw $ ip link set dev sw1p49 up
sw $ ip address add dev sw1p49 192.168.1.1/24
```

Tunnel Configuration
--------------------

You need a GRE module in order to set up GRE tunnels:

```
sw $ modprobe ip-gre
```

#### Flat Configuration

In flat configuration, overlay and underlay traffic share the same VRF:

```
   +------------------( switch )-------------------+
   |                                               |
   |   overlay          GRE         transport      |
---|-+ 192.168.1.1      1.2.3.4 +-- 192.168.99.1 +=|===
   |                                               |
   +-----------------------------------------------+
```

First, set up the tunnel itself:

```
sw $ ip tunnel add name g mode gre local 1.2.3.4 remote 1.2.3.5 tos inherit
sw $ ip link set dev g up
sw $ ip address add dev g 1.2.3.4/32
```

Or, if you want to use GRE keys:

```
sw $ ip tunnel add name g mode gre local 1.2.3.4 remote 1.2.3.5 tos inherit \
         key 123
```

Or:

```
sw $ ip tunnel add name g mode gre local 1.2.3.4 remote 1.2.3.5 tos inherit \
         ikey 456 okey 789
```

Note that the tunnel remote address must be reachable from this node. E.g.:

```
sw $ ip link set dev sw1p51 up
sw $ ip address add dev sw1p51 192.168.99.1/24
sw $ ip route add 1.2.3.5/32 via 192.168.99.2
```

At this point, it's possible to direct traffic at the tunnel:

```
sw $ ip route add 192.168.2.0/24 dev g
sw $ ip route add 2001:db8:2::/56 dev g
```

And verify that the individual routes have been offloaded:

```
sw $ ip route show table local dev g
local 1.2.3.4 dev g proto kernel scope host src 1.2.3.4 offload
sw $ ip route show dev g
192.168.2.0/24 scope link offload
sw $ ip -6 route show dev g
2001:db8:2::/56 metric 1024 offload pref medium
```

**Note:** In 4.14, IPv6 routes as not marked as offloaded even though they
actually are.

#### Hierarchical Configuration

This is similar in spirit to the flat configuration, however now the GRE
netdevice has a bound device that selects a VRF to use for underlay traffic.
Typically this would be a different VRF than the one with the GRE netdevice
itself, but it doesn't have to be.

This is how the setting looks like:

```
   +------------------( switch )-------------------+
   |                                               |   <-- VRF ol
   |   overlay           GRE                       |
---|-+ 192.168.1.1        ^                        |
   |                      |                        |
   | - - - - - - - - - - -|- - - - - - - - - - - - |
   |                      v                        |   <-- VRF ul
   |                    dummy       transport      |
   |                    1.2.3.4 +-- 192.168.99.1 +=|===
   |                                               |
   +-----------------------------------------------+
```

First, create the VRFs themselves. For more details on that, see
[[Virtual Routing and Forwarding (VRF)]]:

```
sw $ ip link add name ol type vrf table 10
sw $ ip link set dev ol up
sw $ ip link add name ul type vrf table 20
sw $ ip link set dev ul up
```

Next create a dummy device to use to select the underlay VRF:

```
sw $ ip link add name d type dummy
sw $ ip link set dev d master ul
sw $ ip link set dev d up
sw $ ip address add dev d 1.2.3.4/32
```

**Note:** In 4.14, it is important that the dummy device is moved to the right
VRF before the first encap route is added. VRF changes after the initial offload
will lead to traffic loss.

Now create a tunnel, using the dummy as a bound device:

```
sw $ ip tunnel add name g mode gre local 1.2.3.4 remote 1.2.3.5 dev d tos inherit
sw $ ip link set dev g master ol
sw $ ip link set dev g up
```

You can of course set input and/or output GRE key like in the case of flat
configuration.

At this point, it's possible to direct traffic at the tunnel:

```
sw $ ip route add vrf ol 192.168.2.0/24 dev g
sw $ ip route add vrf ol 2001:db8:2::/56 dev g
```

Also remember to put the ports that connect to overlay and underlay network to
their right VRF. E.g.:

```
sw $ ip link set dev sw1p49 master ol
sw $ ip link set dev sw1p51 master ul
```

Features and Limitations
------------------------

Only tunnels satisfying the following conditions are currently offloaded:

- Only GRE tunnels (IPv4 underlay).
- Both local and remote addresses shall be given (NBMA tunnels and LWT are
  currently not supported).
- TTL and TOS shall both be `inherit` (note that the latter is not a default
  setting in Linux).
- No two tunnels that share underlay will share local address (i.e. dispatch
  based on tunnel key is not supported). Violating this rule leads to invocation
  of abort mechanism (see [[Static Routing]]).
- Sequence numbers and checksumming shall not be used.
- There shall be an encapsulating route, decap-only tunnels are currently not
  supported.

The tunnel may have ikey and/or okey set, and if it has both, the two may
differ.

Further Resources
-----------------

1. man ip-tunnel
2. https://www.deepspace6.net/docs/iproute2tunnel-en.html
