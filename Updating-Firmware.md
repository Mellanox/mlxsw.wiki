##### Table of Contents
1. [Mellanox Firmware Tools (MFT)](#mft)
2. [Getting the Firmware](#get_fw)
3. [Updating Firmware](#update_fw)
4. [Future Plans](#future_plans)
5. [Further Resources](#resources)

<a name="mft"/>
Mellanox Firmware Tools (MFT)
-----------------------------

Firmware update is performed using the `MFT` software package. The latest
version of `MFT` is available [here][1].

To install `MFT`, run:

```
$ tar -xf mft-<ver>.tgz
$ mft-<ver>/install.sh
```

To launch `MFT`, run:

```
$ mst start
Starting MST (Mellanox Software Tools) driver set
Loading MST PCI module - Success
Loading MST PCI configuration module - Success
Create devices
$ mst status
MST modules:
------------
    MST PCI module loaded
    MST PCI configuration module loaded

MST devices:
------------
/dev/mst/mt52100_pciconf0        - PCI configuration cycles access.
                                   domain:bus:dev.fn=0000:03:00.0 addr.reg=88 data.reg=92
                                   Chip revision is: 00
/dev/mst/mt52100_pci_cr0         - PCI direct access.
                                   domain:bus:dev.fn=0000:03:00.0 bar=0xf5000000 size=0x400000
                                   Chip revision is: 00
```

**Note:** `MFT` needs to be re-installed following every kernel update.

<a name="get_fw"/>
Getting the Firmware
--------------------

The firmware is packed in a tarball together with the [installation files][3],
as an `*.mfa` file. In addition, firmware files are available separately
[here][4]. It's advisable to always use the latest available version.

<a name="update_fw"/>
Updating Firmware
-----------------

To update the firmware, `mlxfwmanager` utility from the `MFT` package may be used:

```
$ mlxfwmanager -d /dev/mst/mt52100_pciconf0 -i mlxsw_spectrum-13.1100.0064.mfa -u -f
```

Where `mlxsw_spectrum-13.1100.0064.mfa` is the firmware file described in the
previous section.

**Note:** The changes take effect following reboot.

<a name="future_plans"/>
Future Plans
------------

We intend to deprecate the aforementioned method in the upcoming months and
instead make the driver load the correct firmware automatically during
initialization. Firmware files and updates will be available via the
[`linux-firmware` repository][2].

<a name="resources"/>
Further Resources
-----------------

1. `mlxfwmanager -h`

[1]: http://www.mellanox.com/page/management_tools
[2]: http://git.kernel.org/cgit/linux/kernel/git/firmware/linux-firmware.git
[3]: http://switchdev.mellanox.com/releases/
[4]: http://switchdev.mellanox.com/firmware/
