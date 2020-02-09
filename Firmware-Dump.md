##### Table of Contents
1. [Dumping Firmware Using mstflint](#dumping-firmware-using-mstflint)
    1. [Dumping Firmware State](#dumping-firmware-state)
2. [Further Resources](#further-resources)

Dumping Firmware Using mstflint
-------------------------------

In order to perform a firmware dump, please install [mstflint][1]. In
Fedora it can be installed using `dnf`:

```
$ dnf install mstflint
```

### Dumping Firmware State

Firmware state is dumped by the tool `mstregdump`. The dump file is used
by Mellanox Support for hardware troubleshooting purposes. In order to
put things in perspective, it is necessary to use it three times to
perform three consecutive register dumps:

```
# for i in {1..3}; do mstregdump 01:00.0 > mstregdump$i; done
```

Where `01:00.0` is the PCI address of the device.

The dump files can then be packed and compressed, and the archive handed
over to the party that requested it.

```
# tar cvJf mstregdump.tar.xz mstregdump[123]
mstregdump1
mstregdump2
mstregdump3
```

Further Resources
-----------------

1. man mstregdump

[1]: https://github.com/Mellanox/mstflint
