The section gives a simplified description of the path a packet goes
through from the time it enters the ASIC until it is scheduled for transmission.
It then continues to describe the various quality of service (QoS) mechanisms
supported by the ASIC and how they affect the previously described path.

##### Table of Contents
1. [Packet's Path](#packets-path)
2. [Data Center Bridging](#data-center-bridging)
    1. [Enhanced Transmission Selection (ETS)](#enhanced-transmission-selection-ets)
    2. [Priority-based Flow Control (PFC)](#priority-based-flow-control-pfc)
        1. [PFC Tx](#pfc-tx)
        2. [PFC Rx](#pfc-rx)
3. [PAUSE Frames](#pause-frames)
4. [Shared Buffers](#shared-buffers)
    1. [Admission Rules](#admission-rules)
    2. [Pool Size](#pool-size)
    3. [Pool Threshold](#pool-threshold)
    4. [Pool Binding](#pool-binding)
    5. [Pool Occupancy](#pool-occupancy)
5. [Further Resources](#further-resources)

The Packet's Path
-----------------

When a packet enters the chip, it is assigned an internal identifier,
Switch Priority (SP), based on its [IEEE 802.1p][1] priority. This priority is
specified in the packet's [Priority Code Point (PCP)][2] field, which is part
of the packet's VLAN header. The mapping between the two is 1:1 and cannot be
changed. Untagged frames are assigned the default SP (0).

Afterwards, the packet is directed to a priority group (PG) buffer in the port's
headroom based on its SP. The port's headroom buffer is used to
store incoming packets on the port while they go through the switch's pipeline
and also to store packets in a lossless flow, which are not allowed to enter the
switch's shared buffer. However, if there is no room for the packet in the
headroom, it gets dropped. Mapping an SP to a PG buffer is explained in the
[ETS section](#enhanced-transmission-selection-ets).

Once outside the switch's pipeline, the packet's ingress port, internal
SP, egress port, and traffic class (TC) are known. Based on these
parameters the packet is classified to ingress and egress buffers in the
switch's shared buffer. In order for it to be eligible to enter the shared
buffer, certain quotas associated with the packet need to be checked.
These quotas and their configuration are described in the [shared
buffers section](#shared-buffers).

The packet stays in the shared buffer until it is transmitted from its
designated egress port. The packet is queued for transmission according
to its Traffic Class (TC). Once in its assigned queue, the packet is
scheduled for transmission based on the chosen traffic selection
algorithm (TSA) employed on the TC and its various parameters. The
mapping from SP to TC and TSA configuration are discussed in the [ETS
section](#enhanced-transmission-selection-ets).

Packets which are not eligible to enter the shared buffer stay in the
headroom if they are associated with a lossless flow (mapped to a
lossless PG).  Otherwise, they are dropped. The configuration of
lossless flows is discussed in the
[PFC](#priority-based-flow-control-pfc) and [PAUSE
frames](#pause-frames) sections.

Data Center Bridging
--------------------

The ASIC supports certain enhancements defined under DCB. For an overview of DCB
and particularly DCB operation in Linux please refer to [this article][3].
The DCB configuration described below is done using the [Open-LLDP][4]
software package. Therefore, it is advised to first go over the
[LLDP document](Link-Layer-Discovery-Protocol).

To enable DCB support in the `mlxsw_spectrum` driver,
`CONFIG_MLXSW_SPECTRUM_DCB=y` is needed.

#### Enhanced Transmission Selection (ETS)

In Linux, packets are stored in a data structure called
[socket buffer (SKB)][5]. One of the fields of the SKB is the `skb_priority`
field. Under DCB operation, the `skb_priority` is used to determine the packet's
TC based on the user priority to TC mapping. The corresponding entity
to the `skb_priority` in the ASIC is the SP.

By default, in Linux, all priorities are mapped to TC 0. To configure a
different mapping, run:

```
$ lldptool -T -i sw1p5 -V ETS-CFG up2tc=0:0,1:1,2:2,3:3,4:4,5:5,6:6,7:7
```

The above command creates 1:1 mapping between SP to TC. In
addition, the command creates 1:1 mapping between SP and PG buffer, as mapping
different flows to different TCs at egress also implies that they should be 
separated at ingress. Since there is 1:1 mapping between PCP value and SP, the
aforementioned effectively means that packets with different PCP values are to
be directed to different buffers at ingress and different TCs at egress.

The default TSA used for each TC is Strict Priority, but it is possible to
change that to ETS, which is implemented in the ASIC using a [weighted round
robin (WRR)][6] algorithm. The device requires that the sum of the weights used
amounts to `100`. Otherwise, changes do not take effect.

To set the TSA for each TC to ETS, run:

```
$ lldptool -T -i sw1p5 -V ETS-CFG tsa=0:ets,1:ets,2:ets,3:ets,4:ets,5:ets,6:ets,7:ets tcbw=12,12,12,12,13,13,13,13
```

To allow neighbouring hosts to know about the ETS configuration, run:

```
$ lldptool -T -i sw1p5 -V ETS-CFG enableTx=yes
```

This can be verified on a neighbouring host by running:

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

#### Priority-based Flow Control (PFC)

To enable PFC for priorities 1, 2 and 3, run:

```
$ lldptool -T -i sw1p5 -V PFC enabled=1,2,3
```

This command enables PFC for both Rx and Tx.

##### PFC Tx

Packets with PFC-enabled priorities stay in their assigned PG buffer in the
port's headroom if they are not eligible to enter the switch's shared buffer. If
the PG buffer is full they are dropped. To prevent that from happening, once
the Xoff threshold in the PG buffer is reached the switch sends a PFC packet
telling the transmitter to stop sending (Xoff) traffic for all the priorities
sharing the same PG.

However, traffic can still ingress through the port until the transmitter
receives and processes the PFC packet. This amount of traffic is known as the
PFC delay allowance and can be set by running the following (in bits):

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

For PFC to work properly, both sides of the link need to be configured
correctly. To do so, the willing bit needs to be set. Run:

```
$ lldptool -T -i sw1p5 -V PFC willing=no
$ lldptool -T -i sw1p5 -V PFC enableTx=yes
```

And on `hostA`:

```
$ lldptool -T -i enp6s0 -V PFC willing=yes
```

When `hostA` receives the switch's PFC TLV, it will use its settings:

```
hostA$ lldptool -t -i enp6s0 -V PFC
IEEE 8021QAZ PFC TLV
         Willing: yes
         MACsec Bypass Capable: no
         PFC capable traffic classes: 8
         PFC enabled: 1 2 3
```

Once the amount of data in the PG buffer goes below the threshold, a PFC packet
is transmitted telling the other side to resume transmission (Xon).

**Note:** Setting a priority as lossless and mapping it to a PG buffer along
with lossy priorities yields unpredictable behavior.

##### PFC Rx

When a PFC packet is received by a port, it stops the TCs to which the
priorities set in the PFC packet are mapped.

**Note:** A PFC packet received for a PFC enabled priority stops lossy
priorities from transmitting if they are mapped to the same TC as the lossless
priority.

PAUSE Frames
------------

To enable PAUSE frames on a port, run:

```
$ ethtool -A sw1p5 autoneg off rx on tx on
```

To query PAUSE frame parameters, run:

```
$ ethtool -a sw1p5
Pause parameters for sw1p5:
Autonegotiate:  off
RX:             on
TX:             on
```

Unlike PFC configuration, it is not possible to set the delay parameter.
Therefore, this delay is automatically set according to the worst case
scenario.

**Note:** Enabling PAUSE frames on a port that has too many PG buffers
configured can result in a failed operation due to the size limit of the
port's headroom.

**Note:** It is not possible to have both PFC and PAUSE frames enabled on a port
at the same time. Trying to do so generates an error.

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

#### Admission Rules

Once out of the switch's pipeline, a packet is admitted into the shared
buffer only if:

```
Ingress{Port}.Usage < Thres && Ingress{Port,PG}.Usage < Thres && Egress{Port}.Usage < Thres && Egress{Port,TC}.Usage < Thres
```

A packet admitted to the shared buffer updates all four quotas.

#### Pool Size

By default, two ingress pools and one egress pool are used.

```
$ devlink sb pool show
pci/0000:03:00.0: sb 0 pool 0 type ingress size 12400032 thtype dynamic
pci/0000:03:00.0: sb 0 pool 1 type ingress size 0 thtype dynamic
pci/0000:03:00.0: sb 0 pool 2 type ingress size 0 thtype dynamic
pci/0000:03:00.0: sb 0 pool 3 type ingress size 200064 thtype dynamic
pci/0000:03:00.0: sb 0 pool 4 type egress size 13220064 thtype dynamic
pci/0000:03:00.0: sb 0 pool 5 type egress size 0 thtype dynamic
pci/0000:03:00.0: sb 0 pool 6 type egress size 0 thtype dynamic
pci/0000:03:00.0: sb 0 pool 7 type egress size 0 thtype dynamic
```

To configure a pool's size and threshold type, run:

```
$ devlink sb pool set pci/0000:03:00.0 pool 0 size 12401088 thtype dynamic
```

To see the current settings of a pool, run:

```
$ devlink sb pool show pci/0000:03:00.0 pool 0
```

**Note:** Control packets (e.g. LACP, STP) use ingress pool number 3 and cannot
be bound to a different pool. It is therefore important to configure it using a
suitable size.

#### Pool Threshold

Limiting the usage of a flow in a pool can be done by using either a static or
dynamic threshold. The threshold type is a pool property and is set as follows:

```
$ devlink sb pool set pci/0000:03:00.0 pool 0 size 12401088 thtype static
```

To set a dynamic threshold, run:

```
$ devlink sb pool set pci/0000:03:00.0 pool 0 size 12401088 thtype dynamic
```

#### Pool Binding

To bind packets originating from a {Port, PG} to an ingress pool, run:

```
$ devlink sb tc bind set pci/0000:03:00.0/1 tc 0 type ingress pool 0 th 9
```

Or use port name instead:

```
$ devlink sb tc bind set sw1p17 tc 0 type ingress pool 0 th 9
```

If the pool's threshold is dynamic, then the value specified as the threshold
is used to calculate the `alpha` parameter:

```
alpha = 2 ^ (th - 10)
```

The range of the passed value is between 3 and 16. The computed `alpha` is used
to determine the maximum usage of the flow according to the following formula:

```
max_usage = alpha / (1 + alpha) * Free_Buffer
```

Where `Free_Buffer` is the amount of non-occupied buffer in the relevant pool.

The following table shows the possible `th` values and their corresponding
maximum usage:

| th   | alpha      | max_usage   |
|:----:|:----------:|:-----------:|
| 3    | 0.0078125  | 0.77%       |
| 4    | 0.015625   | 1.53%       |
| 5    | 0.03125    | 3.03%       |
| 6    | 0.0625     | 5.88%       |
| 7    | 0.125      | 11.11%      |
| 8    | 0.25       | 20%         |
| 9    | 0.5        | 33.33%      |
| 10   | 1          | 50%         |
| 11   | 2          | 66.66%      |
| 12   | 4          | 80%         |
| 13   | 8          | 88.88%      |
| 14   | 16         | 94.11%      |
| 15   | 32         | 96.96%      |
| 16   | 64         | 98.46%      |

To see the current settings of binding of {Port, PG} to an ingress pool, run:

```
$ devlink sb tc bind show sw1p17 tc 0 type ingress
sw1p17: sb 0 tc 0 type ingress pool 0 threshold 10
```

Similarly for egress, to bind packets directed to a {Port, TC} to an egress
pool, run:

```
$ devlink sb tc bind set sw1p17 tc 0 type egress pool 4 th 9
```

If the pool's threshold is static, then its value is treated as the maximum
number of bytes that can be used by the flow.

The admission rule requires that the port's usage is also smaller than the
maximum usage. To set a threshold for a port, run:

```
$ devlink sb port pool set sw1p17 pool 0 th 15
```

The static threshold can be used to set minimal and maximal usage. To set 
minimal usage, the static threshold should be set to 0, in which case the
flow never enters the specified pool. Maximal usage can be configured by
setting the threshold to the pool's size or larger.

**Note:** Packets associated with a lossless flow can only stay in the headroom
if the per-Port and per-{Port, TC} quotas of the egress port are set to
the maximum allowed. Otherwise, they are dropped.

**Note:** When binding a lossless PG to a pool, the size of the pool and
the quota assigned to the {Port, PG} must be something other than zero.

#### Pool Occupancy

It is possible to take a snapshot of the shared buffer usage with the following
command:

```
$ devlink sb occupancy snapshot pci/0000:03:00.0
```

Once the snapshot is taken, the user may query the current and maximum usage
by:
* Pool
* {Port, Pool}
* {Port, PG}
* {Port, TC}

This is especially useful when trying to determine optimal sizes and thresholds.

**Note:** The snapshot is not atomic. However, the interval between the
different measurements composing it is as minimal as possible, thus making the
snapshot as accurate as possible.

**Note:** Queries following a failed snapshot are invalid.

To monitor the current and maximum occupancy of a port in a pool and to
display current and maximum usage of {Port, PG/TC} in a pool, run:

```
$ devlink sb occupancy show sw1p17
sw1p17:
  pool: 0:          0/0       1:          0/0       2:          0/0       3:          0/0
        4:          0/0       5:          0/0       6:          0/0       7:          0/0
  itc:  0(0):       0/0       1(0):       0/0       2(0):       0/0       3(0):       0/0
        4(0):       0/0       5(0):       0/0       6(0):       0/0       7(0):       0/0
  etc:  0(4):       0/0       1(4):       0/0       2(4):       0/0       3(4):       0/0
        4(4):       0/0       5(4):       0/0       6(4):       0/0       7(4):       0/0
```

To clear the maximum usage (watermark), run:

```
$ devlink sb occupancy clearmax pci/0000:03:00.0
```

A new maximum usage is tracked from the time the clear operation is performed.

Further Resources
-----------------

1. [Wikipedia article on DCB][7]
2. man lldptool-ets
3. man lldptool-pfc
4. man ethtool
5. man devlink
6. man devlink-sb

[1]: https://en.wikipedia.org/wiki/IEEE_802.1p
[2]: https://en.wikipedia.org/wiki/IEEE_802.1Q#Frame_format
[3]: http://open-lldp.org/dcb_overview
[4]: http://open-lldp.org/
[5]: http://vger.kernel.org/~davem/skb.html
[6]: https://en.wikipedia.org/wiki/Weighted_round_robin
[7]: https://en.wikipedia.org/wiki/Data_center_bridging
