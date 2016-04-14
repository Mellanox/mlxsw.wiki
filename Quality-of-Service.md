The document starts by giving a simplified description of the path a packet goes
through from the time it enters the ASIC until it is scheduled for transmission.
It then continues to describe the various quality of service (QoS) mechanisms
supported by the ASIC and how they affect the previously described path.

#### Table of Contents
1. [Packet's Path](#packet_path)
2. [Data Center Bridging](#dcb)
  1. [Enhanced Transmission Selection (ETS)](#ets)
  2. [Priority-based Flow Control (PFC)](#pfc)
    1. [PFC Tx](#pfc_tx)
	2. [PFC Rx](#pfc_rx)
3. [PAUSE Frames](#pause)
4. [Shared Buffers](#shared_buffers)
  1. [Admission Rules](#admission_rules)
  2. [Pool Size](#pool_size)
  3. [Pool Threshold](#pool_threshold)
  4. [Pool Binding](#pool_binding)
  5. [Pool Occupancy](#pool_occ)
5. [Further Resources](#resources)

<a name="packet_path"/>
Packet's Path
-------------

When a packet enters the chip it is assigned an internal identifier called the
Switch Priority based on its [IEEE 802.1p][1] priority. This priority is
specified in the packet's [Priority Code Point (PCP)][2] field, which is part
of the packet's VLAN header. The mapping between the two is 1:1 and can not be
changed. Untagged frames are assigned the default Switch Priority - 0.

Next, the packet is directed to a priority group (PG) buffer in the port's
headroom based on its Switch Priority. The port's headroom buffer is used to
store incoming packets for the port while they go through the switch's pipeline
and also to store packets of a lossless flow, which are not allowed to enter the
switch's shared buffer. However, if there is no room for the packet in headroom,
it is dropped. Mapping a Switch Priority to a PG buffer is explained in the
[ETS section](#ets).

Once out of the switch's pipeline, the packet's ingress port, internal Switch
Priority, egress port and traffic class (TC) are known. Based on these values
the packet is classified to an ingress and egress buffers in the switch's shared
buffer. In order to be eligible to enter the shared buffer certain quotas
associated with the packet need to be checked. These quotas and their
configuration are described in the [shared buffers section](#shared_buffers).

The packet will stay in the shared buffer until it is transmitted from its
designated egress port. The packet is queued for transmission according to its
TC. Once in its assigned queue the packet will be scheduled for transmission
based on the chosen traffic selection algorithm (TSA) employed on the TC and its
various parameters. The mapping from Switch Priority to TC and TSA configuration
are discussed in the [ETS section](#ets).

Packets that are not eligible to enter the shared buffer stay in the headroom if
they are associated with a lossless flow (mapped to a lossless PG); otherwise,
they are dropped. The configuration of lossless flows is discussed in the
[PFC](#pfc) and [PAUSE frames](#pause) sections.

<a name="dcb"/>
Data Center Bridging
--------------------

The ASIC supports certain enhancements defined under DCB. For an overview of DCB
and particularly DCB operation in Linux please refer [this article][3].
The DCB configuration described below is done using the [Open-LLDP][4]
software package. Therefore, it is advised to first go over the
[LLDP document](Link-Layer-Discovery-Protocol).

To enable DCB support in the `mlxsw_spectrum` driver
`CONFIG_MLXSW_SPECTRUM_DCB=y` is needed.

<a name="ets"/>
### Enhanced Transmission Selection (ETS)

In Linux, packets are stored in a data structure called
[socket buffer (skb)][5]. One of the fields of the skb is the `skb_priority`
field. Under DCB operation the `skb_priority` is used to determine the packet's
TC based on the user priority to traffic class mapping. The corresponding entity
to the `skb_priority` in the ASIC is the Switch Priority.

By default, in Linux, all priorities are mapped to TC 0. To configure a
different mapping:

```
$ lldptool -T -i sw1p5 -V ETS-CFG up2tc=0:0,1:1,2:2,3:3,4:4,5:5,6:6,7:7
```

The above command will create 1:1 mapping between Switch Priority to TC. In
addition, the command will create 1:1 mapping between Switch Priority and PG
buffer, as mapping different flows to different TCs at egress also implies they
should be separated at ingress. Since there is 1:1 mapping between PCP value and
Switch Priority the above effectively means that packets with different PCP
values will be directed to different buffers at ingress and different TCs at
egress.

The default TSA used for each TC is Strict Priority, but it is possible to
change that to ETS, which is implemented in the ASIC using the [weighted round
robin (WRR)][6] algorithm. The device requires that the sum of weights used
will amount to `100`. Changes will not take effect otherwise.

To set the TSA for each TC to ETS:
```
$ lldptool -T -i sw1p5 -V ETS-CFG tsa=0:ets,1:ets,2:ets,3:ets,4:ets,5:ets,6:ets,7:ets tcbw=12,12,12,12,13,13,13,13
```

To allow neighbouring hosts know about the ETS configuration:

```
$ lldptool -T -i sw1p5 -V ETS-CFG enableTx=yes
```

This can be verified on a neighbouring host by:

```
hostA$ lldptool -i enp6s0 -n -t -V ETS-CFG
IEEE 8021QAZ ETS Configuration TLV
         Willing: yes
         CBS: not supported
         MAX_TCS: 8
         PRIO_MAP: 0:0 1:1 2:2 3:3 4:4 5:5 6:6 7:7
         TC Bandwidth: 12% 12% 12% 12% 13% 13% 13% 13%
         TSA_MAP: 0:ets 1:ets 2:ets 3:ets 4:ets 5:ets 6:ets 7:ets
```

<a name="pfc"/>
### Priority-based Flow Control (PFC)

To enable PFC for priorities 1, 2 and 3:

```
$ lldptool -T -i sw1p5 -V PFC enabled=1,2,3
```

The above command will enable PFC for both Rx and Tx.

<a name="pfc_tx"/>
#### PFC Tx

Packets with PFC-enabled priorities will stay in their assigned PG buffer in the
port's headroom if they are not eligible to enter the switch's shared buffer. If
the PG buffer is full they will be dropped. To prevent that from happening, once
the Xoff threshold in the PG buffer is reached the switch will send a PFC packet
telling the transmitter to stop sending (Xoff) traffic for all the priorities
sharing the same PG.

However, traffic can still ingress through the port until the transmitter
received and processed the PFC packet. The amount of traffic is known as the
PFC delay allowance and can be set as follows (in bits):

```
$ lldptool -T -i sw1p5 -V PFC delay=32768
```

The resulting PG buffer:

```
                         +----------------+   +
                         |                |   |
                         |                |   |
                         |                |   |
                         |                |   |
                         |                |   |
                         |                |   | Delay
                         |                |   |
                         |                |   |
                         |                |   |
                         |                |   |
                         |                |   |
    Xon/Xoff threshold   +----------------+   +
                         |                |   |
                         |                |   | 2 * MTU
                         |                |   |
                         +----------------+   +
```

If packets continue to be dropped, then the delay value should be increased.

For PFC to work properly both sides of the link need to be configured correctly.
To do so the willing bit needs to be set:

```
$ lldptool -T -i sw1p5 -V PFC willing=no
$ lldptool -T -i sw1p5 -V PFC enableTx=yes
```

And on `hostA`:

```
$ lldptool -T -i enp6s0 -V PFC willing=yes
```

When `hostA` receives the switch's PFC TLV it will use its settings:

```
hostA$ lldptool -t -i enp6s0 -V PFC
IEEE 8021QAZ PFC TLV
         Willing: yes
         MACsec Bypass Capable: no
         PFC capable traffic classes: 8
         PFC enabled: 1 2 3
```

Once the amount of data in the PG buffer goes below the threshold a PFC packet
will be transmitted telling the other side to resume transmission (Xon).

**Note:** Setting a priority as lossless and mapping it to a PG buffer along
with lossy priorities will result in undefined behavior.

<a name="pfc_rx"/>
#### PFC Rx

When a PFC packet is received by a port it will stop the traffic classes to
which the priorities set in the PFC packet are mapped to.

**Note:** PFC packet received for a PFC enabled priority will stop lossy
priorities from transmitting if they are mapped to the same TC as the lossless
priority.

<a name="pause"/>
PAUSE Frames
------------

To enable PAUSE frames on a port:

```
$ ethtool -A sw1p5 autoneg off rx on tx on
```

To query PAUSE frames parameters:

```
$ ethtool -a sw1p5
Pause parameters for sw1p5:
Autonegotiate:  off
RX:             on
TX:             on
```

Unlike PFC configuration, it is not possible to set the delay parameter.
Therefore, this delay is set automatically according to the worst-case
scenario.

**Note:** Enabling PAUSE frames on a port that has too many PG buffers
configured can result in a failed operation due to size limit of the port's
headroom.

**Note:** It is not possible to have both PFC and PAUSE frames enabled on a port
at the same time. Trying to do so will generate an error.

<a name="shared_buffers"/>
Shared Buffers
--------------

As explained above, packets are admitted to the switch's shared buffer from the
port's headroom and stay there until they are transmitted out of the switch.

The device has two types of pools, ingress and egress. The pools are used as
containers for packets and allow a user to limit the amount of traffic:
* From a port
* From a {Port, PG buffer}
* To a port
* To a {Port, TC}

The limit can be either a specified amount of bytes (static) or a percentage of
the pool's size (dynamic).

<a name="admission_rules"/>
#### Admission Rules

Once out of the switch's pipeline, a packet will be admitted into the shared
buffer only if:

```
Ingress{Port}.Usage < Thres && Ingress(Port,PG}.Usage < Thres && Egress{Port}.Usage < Thres && Egress{Port,TC}.Usage < Thres
```

A packet admitted to the shared buffer will update all four quotas.

<a name="pool_size"/>
#### Pool Size

By default, two ingress pools and one egress pool are used:

```
XXX: Jiri, please complete this
```

To configure a pool's size and threshold type:

```
XXX: Jiri, please complete this
```

To see the current settings of a pool:

```
XXX: Jiri, please complete this
```

**Note:** Control packets (e.g. LACP, STP) use ingress pool number 3 and can
not be bound to a different pool. It is therefore important not configure a too
small size for it.
XXX: Jiri, maybe we should add a check in the driver?

<a name="pool_threshold"/>
#### Pool Threshold

Limiting the usage of a flow in a pool can be done by using either a static or
dynamic threshold. The threshold type is a pool property and is set as follows:

```
XXX: Jiri, please complete this
```

For a static threshold. To set a dynamic threshold:

```
XXX: Jiri, please complete this
```

<a name="pool_binding"/>
#### Pool Binding

To bind packets originating from a {Port, PG} to an ingress pool:

```
XXX: Jiri, please complete this
```

In case the pool's threshold is dynamic, then the value specified as the
threshold will be used to calculate the `alpha` parameter:

```
alpha = 2 ^ (passed_value - 10)
```

The range of the passed value is between 0 to 20. The computed `alpha` is used
to determine the maximum usage of the flow:

```
max_usage = alpha / (1 + alpha) * Free_Buffer
```

While `Free_Buffer` is the amount of none-occupied buffer in the relevant pool.

Similarly for egress, to bind packets directed to a {Port, TC} to an egress
pool:

```
XXX: Jiri, please complete this
```

In case the pool's threshold is static, then its value is treated as the maximum
number of bytes that can be used by the flow.

The admission rule requires that the port's usage will also be smaller than the
maximum usage. To set a threshold for a port:

```
XXX: Jiri, please complete this
```

The static threshold can be used to set minimal and maximal usage. In the first
case the static threshold should be set to 0, in which case the flow will never
enter the specified pool. Maximal usage can be configured by setting the
threshold to the pool's size or larger.

**Note:** Packets associated with a lossless flow can only stay in the headroom
if the quota associated with the egress port is set to the maximum allowed. They
will be dropped otherwise.

<a name="pool_occ"/>
#### Pool Occupancy

It is possible to take a snapshot of the shared buffer usage using the following
command:

```
XXX: Jiri, please complete this
```

Once the snapshot is taken, one can query the current and maximum usage per:
* Pool
* {Port, Pool}
* {Port, PG}
* {Port, TC}

This is especially useful when trying to determine optimal sizes and thresholds.

**Note:** The snapshot is not atomic. However, the interval between the
different measurements composing it is as minimal as possible, thus making the
snapshot as accurate as possible.

**Note:** Queries following a failed snapshot are invalid.

To monitor the current and maximum occupancy of a pool:

```
XXX: Jiri, please complete this
```

To see the current and maximum usage of a port in a pool:

```
XXX: Jiri, please complete this
```

Similarly, current and maximum usage of {Port, PG/TC} in a pool:

```
XXX: Jiri, please complete this
```

To clear the maximum usage (watermark):

```
XXX: Jiri, please complete this
```

A new maximum usage is tracked since the time the clear was performed.

<a name="resources"/>
Further Resources
-----------------

1. [Wikipedia article on DCB][7]
2. man lldptool-ets
3. man lldptool-pfc
4. man ethtool
5. man devlink

[1]: https://en.wikipedia.org/wiki/IEEE_802.1p
[2]: https://en.wikipedia.org/wiki/IEEE_802.1Q#Frame_format
[3]: http://open-lldp.org/dcb_overview
[4]: http://open-lldp.org/
[5]: http://vger.kernel.org/~davem/skb.html
[6]: https://en.wikipedia.org/wiki/Weighted_round_robin
[7]: https://en.wikipedia.org/wiki/Data_center_bridging
