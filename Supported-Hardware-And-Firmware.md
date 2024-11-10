##### Table of Contents
1. [Supported Platforms](#supported-platforms)
2. [Supported Firmware](#supported-firmware)
3. [Supported Cables](#supported-cables)

Supported Platforms
-------------------

| Product                     | Description                                                                                      |
|:----------------------------|:-------------------------------------------------------------------------------------------------|
| Mellanox SN2700, SN2740     | Spectrum<sup>TM</sup> based 100GbE 1U Open Ethernet Switch with, 32 QSFP28 ports                 |
| Mellanox SN2410             | Spectrum<sup>TM</sup> based 25GbE/100GbE 1U Open Ethernet Switch, 48 SFP28 ports, 8 QSFP28 ports |
| Mellanox SN2100             | Spectrum<sup>TM</sup> based 100GbE 1U Open Ethernet switch, 16 QSFP28 ports                      |
| Mellanox SN2010             | Spectrum<sup>TM</sup> based 25GbE/100GbE 1U Open Ethernet Switch, 18 SFP28 ports, 4 QSFP28 ports |
| Mellanox SN3700             | Spectrum-2<sup>TM</sup> based 200GbE 1U Open Ethernet switch, 32 QSFP28 ports                    |
| Mellanox SN3700C            | Spectrum-2<sup>TM</sup> based 100GbE 1U Open Ethernet switch, 32 QSFP28 ports                    |
| Mellanox SN3800             | Spectrum-2<sup>TM</sup> based 100Gbe 2U Open Ethernet switch, 64 QSFP28 ports                    |
| Mellanox SN3420             | Spectrum-2<sup>TM</sup> based 25GbE/100GbE 1U Open Ethernet switch, 48 SFP28 ports and 12 QSFP28 ports |
| Mellanox SN4600             | Spectrum-3 <sup>TM</sup> based 200GbE 2U Open Ethernet switch, 64 QSFP56 ports                   |
| Mellanox SN4600C            | Spectrum-3 <sup>TM</sup> based 100GbE 2U Open Ethernet switch, 64 QSFP28 ports         |
| Mellanox SN4410             | Spectrum-3 <sup>TM</sup> based 400GbE 1U Open Ethernet Switch, 24 QSFP-DD28 and 8 QSFP-DD ports         |
| Mellanox SN4700             | Spectrum-3 <sup>TM</sup> based 400GbE 1U Open Ethernet Switch, 32 QSFP-DD ports         |
| DNI TX4810                  | Spectrum<sup>TM</sup> based 10GbE 1U Open Ethernet switch, 48 SFP28 ports |
| Mellanox SN5600             | Spectrum-4 <sup>TM</sup> based 800GbE 2U Open Ethernet Switch, 64 OSFP 800GbE ports, 1 SFP28 25GbE port |

Supported Firmware
------------------

Spectrum `mellanox/mlxsw_spectrum-13.2010.1502` - Available via [linux-firmware][1].

**NOTE**: mlxsw driver enforces earlier version 13.2010.1006. It is
recommended to update it manually.

Spectrum-2 `mellanox/mlxsw_spectrum-29.2010.1502` - Available via [linux-firmware][1].

**NOTE**: mlxsw driver enforces earlier version 29.2010.1006. It is
recommended to update it manually.

Spectrum-3 `mellanox/mlxsw_spectrum-30.2010.1502` - Available via [linux-firmware][1].

**NOTE**: mlxsw driver enforces earlier version 30.2010.1006. It is
recommended to update it manually.

TX4810 48x10G DENT system by DNI - as bundled with DENT OS.

Spectrum-4 `mellanox/mlxsw_spectrum-34.xxxx.xxxx` - Available via [linux-firmware][1].

Supported Cables
----------------

For a list of the Mellanox supported cables please visit the
LinkX<sup>TM</sup> [Cables and Transceivers page][2].

SN2XXX/TX4810 Supported Speeds
------------------------------

| Speed [GbE] | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations |
|:------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:------------|
| 100(4x)     | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 100(4x)     | +              | +            | +            | +            | AOM    | Up to 80km       |             |
| 100(4x)     | +              | +            | +            | +            | Copper | Up to 5          |             |
| 25/50(2x)   | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 25/50(2x)   | +              | +            | +            | +            | AOM    | Up to 10km       |             |
| 25/50(2x)   | +              | +            | +            | +            | Copper | Up to 5          |             |
| 10/40       | +              | -            | +            | +            | Optic  | Up to 100        |             |
| 10/40       | +              | -            | +            | +            | AOM    | Up to 80km       |             |
| 10/40       | +              | -            | +            | +            | Copper | Up to 5          |             |
| 1           | +              | -            | -            | +            | Optic  | Up to 100        |             |
| 1           | +              | -            | -            | +            | Copper | Up to 5          |             |

SN3700/SN3700C/SN3420 Supported Speeds
--------------------------------------

| Speed [GbE]        | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations |
|:-------------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:------------|
| 200 100(2x) 50(1x) | +              | +            | -            | -            | Optic  | Up to 30         |             |
| 200 100(2x) 50(1x) | +              | +            | -            | -            | AOM    | Up to 100        |             |
| 200 100(2x) 50(1x) | +              | +            | -            | -            | Copper | Up to 3          |             |
| 100(4x)            | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 100(4x)            | +              | +            | -            | +            | AOM    | Up to 80km       |             |
| 100(4x)            | +              | +            | -            | +            | Copper | Up to 5          |             |
| 25/50(2x)          | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 25/50(2x)          | +              | +            | +            | +            | AOM    | Up to 10km       |             |
| 25/50(2x)          | +              | +            | +            | +            | Copper | Up to 5          |             |
| 10/40              | +              | -            | +            | +            | Optic  | Up to 100        |             |
| 10/40              | +              | -            | +            | +            | AOM    | Up to 10km       |             |
| 10/40              | +              | -            | +            | +            | Copper | Up to 5          |             |
| 1                  | +              | -            | -            | +            | Optic  | Up to 100        |             |
| 1                  | +              | -            | -            | +            | Copper | Up to 5          |             |

SN3800 Supported Speeds
-----------------------

| Speed [GbE] | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations                         |
|:------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:----------------------------------- |
| 100         | -              | +            | -            | +            | Optic  | Up to 30         |                                     |
| 100         | -              | +            | -            | +            | Copper | Up to 5          |                                     |
| 25/50       | -              | +            | +            | +            | Optic  | Up to 30         |                                     |
| 25/50       | -              | +            | +            | +            | Copper | Up to 5          |                                     |
| 10/40       | -              | -            | -            | +            | Optic  | Up to 30         | 10GBASE-T modules are not supported |
| 10/40       | -              | -            | -            | +            | Copper | Up to 5          | 10GBASE-T modules are not supported |

SN4600/SN4600C Supported Speeds
-------------------------------

| Speed [GbE] | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations |
|:------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:------------|
| 200(4x)     | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 200(4x)     | +              | +            | -            | +            | Copper | Up to 2.5        |             |
| 100(2x)     | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 100(2x)     | +              | +            | -            | +            | Copper | Up to 2.5        |             |
| 100(4x)     | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 100(4x)     | +              | +            | -            | +            | Copper | Up to 3          |             |
| 25/50(2x)   | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 25/50(2x)   | +              | +            | +            | +            | Copper | Up to 5          |             |
| 50          | +              | +            | -            | -            | Optic  | Up to 50         |             |
| 50          | +              | +            | -            | -            | Copper | Up to 2.5        |             |
| 10/40       | +              | -            | +            | +            | Optic  | Up to 100        |             |
| 10/40       | +              | -            | +            | +            | Copper | Up to 5          |             |
| 1           | +              | -            | -            | +            | Optic  | Up to 5          |             |
| 1           | +              | -            | -            | +            | Copper | Up to 5          |             |

SN4700/SN4410 Supported Speeds
------------------------------

| Speed [GbE] | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations |
|:------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:------------|
| 400(8x)     | +              | +            | -            | -            | Optic  | Up to 50         |             |
| 400(8x)     | +              | +            | -            | -            | Copper | Up to 2.5        |             |
| 200(4x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 200(4x)     | +              | +            | -            | -            | Copper | Up to 2.5        |             |
| 100(2x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 100(2x)     | +              | +            | -            | -            | Copper | Up to 2.5        |             |
| 100(4x)     | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 100(4x)     | +              | +            | -            | +            | Copper | Up to 5          |             |
| 25/50(2x)   | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 25/50(2x)   | +              | +            | +            | +            | Copper | Up to 5          |             |
| 50          | +              | +            | -            | -            | Optic  | Up to 50         |             |
| 50          | +              | +            | -            | -            | Copper | Up to 2.5        |             |
| 10/40       | +              | -            | -            | +            | Optic  | Up to 100        |             |
| 10/40       | +              | -            | -            | +            | Copper | Up to 5          |             |
| 1           | +              | -            | -            | +            | Optic  | Up to 5          |             |
| 1           | +              | -            | -            | +            | Copper | Up to 5          |             |

SN5600 Supported Speeds
-----------------------

| Speed [GbE] | AutoNeg        | Force RS FEC | Force FC FEC | Force NO FEC | Cable  | Cable Length (m) | Limitations |
|:------------|:---------------|:-------------|:-------------|:-------------|:-------|:-----------------|:------------|
| 800(8x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 800(8x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 400(8x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 400(8x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 400(4x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 400(4x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 200(4x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 200(4x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 200(2x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 200(2x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 100(4x)     | +              | +            | -            | +            | Optic  | Up to 100        |             |
| 100(4x)     | +              | +            | -            | +            | Copper | Up to 5          |             |
| 100(2x)     | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 100(2x)     | +              | +            | -            | -            | Copper | Up to 5          |             |
| 100         | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 100         | +              | +            | -            | -            | Copper | Up to 5          |             |
| 25/50(2x)   | +              | +            | +            | +            | Optic  | Up to 100        |             |
| 25/50(2x)   | +              | +            | +            | +            | Copper | Up to 5          |             |
| 50          | +              | +            | -            | -            | Optic  | Up to 100        |             |
| 50          | +              | +            | -            | -            | Copper | Up to 5          |             |
| 10/40       | +              | -            | -            | +            | Optic  | Up to 100        |             |
| 10/40       | +              | -            | -            | +            | Copper | Up to 5          |             |
| 1           | +              | -            | -            | +            | Optic  | Up to 5          |             |
| 1           | +              | -            | -            | +            | Copper | Up to 5          |             |

[1]: https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/mellanox
[2]: https://www.nvidia.com/en-eu/networking/interconnect/
