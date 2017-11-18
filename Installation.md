The operating system shipped with the switch is either a [Fedora
Remix][1] with a [Stable kernel][2], which tracks the `stable` tree or
an out-of-the-box Ubuntu. Please refer to the [Installing a New Kernel
page](Installing-a-New-Kernel) for more information regarding kernel
versioning. It is possible to use other Linux distributions, including
unmodified Fedora, which is available [here][3].

By default, the switch comes pre-installed with [ONIE][4], which provides an
open install environment for bare metal network switches. However, [PXE][5]
installation is also possible. This document describes both methods.

**Note:** Installing using PXE uninstalls ONIE, which might be required by
other operating systems.

##### Table of Contents
1. [Getting the Installation Files](#getting-the-installation-files)
2. [Default Credentials](#default-credentials)
3. [Installing with ONIE](#installing-with-onie)
    1. [Preparing the Installation](#preparing-the-installation)
    2. [Performing the Installation](#performing-the-installation)
    3. [Uninstalling](#uninstalling)
4. [Installing with PXE](#installing-with-pxe)
    1. [Preparing the Installation](#preparing-the-installation-1)
    2. [Performing the Installation](#performing-the-installation-1)
5. [Post Installation Steps (Ubuntu only)](#post-installation-steps-ubuntu-only)
6. [Customizing the Installation](#customizing-the-installation)
7. [Installing ONIE](#installing-onie)
    1. [Using PXE](#using-pxe)
    2. [Using a USB drive](#using-a-usb-drive)
    3. [Using kexec](#using-kexec)
8. [Troubleshooting](#troubleshooting)
    1. [Automatic Module Loading](#automatic-module-loading)

Getting the Installation Files
------------------------------

Both the Fedora Remix and Ubuntu installation tarballs are available
[here][8]. The following files are included in the provided Fedora Remix/Ubuntu
tarballs:

* The operating system ISO file
* The operating system ONIE installer (if using ONIE)
* An auto-install file ([kickstart][6] or [preseed][15] for Fedora Remix
  and Ubuntu, respectively)
* A matching firmware file

Default Credentials
-------------------

**User:** root
**Password:** switchdevftw

The root password can be easily changed by editing the `rootpw` command
in the kickstart file or by editing the `passwd/root-password` command
in the preseed file. It is **highly** recommended to do so!

Installing with ONIE
--------------------

The ONIE project describes a variety of [installation options][7]. This section
describes installation using an HTTP server accessible through the management
port on the switch.

#### Preparing the Installation
The extracted contents of the ISO file, the ONIE installer and the kickstart
file (e.g. `install-onie.ks`), should all be accessible through an HTTP server.

To extract the contents from the ISO file, you must first mount it. Run:

```
$ mount -o loop,ro -t iso9660 /path/file.iso /path/iso/directory
```

Then copy the contents over to the HTTP server directory. Run:

```
$ cp -r /path/iso/directory /path/http/server
```

Finally, edit the auto-install file to point to the HTTP server:

* In the kickstart file, edit the `url` command to point to the
  extracted ISO directory.
* In the preseed file, edit the `mirror/http/hostname` and
  `mirror/http/directory` values to point to the HTTP server and the
  directory within the server, respectively.

**Note:** The ONIE installer makes a few assumptions about the location and
name of the auto-install. In the provided Fedora Remix ONIE package, it
is assumed that the kickstart file is named `install-onie.ks` and that
it is located in a directory called `ks`, placed next to the ONIE
installer. For example:

```
├── ks
│   ├── install-onie.ks
├── mlxsw-4.6.0-0.rc7.git1.1-ONIE-installer.bin
```

And in the provided Ubuntu ONIE package, it is assumed that the file is named
preseed.cfg and is located in a directory called `preseed` placed next to the ONIE
installer. For example:

```
├── preseed
│   ├── preseed.cfg
├── mlxsw-UBUNTU16-ONIE-installer.bin
```

#### Performing the Installation

Reboot the switch and select `ONIE: Resuce` in GRUB menu as the [discovery
phase][9] is unnecessary:

```
 +----------------------------------------------------------------------------+
 | ONIE: Install OS                                                           |
 |*ONIE: Rescue                                                               |
 | ONIE: Uninstall OS                                                         |
 | ONIE: Update ONIE                                                          |
 | ONIE: Embed ONIE                                                           |
 |                                                                            |
```

In the ONIE prompt run the following:

```
ONIE:/ # onie-nos-install http://server/provided-ONIE-installer.bin
```

From this point on, the installation is completely automatic. Once it is complete, the
switch reboots into the newly installed system.

#### Uninstalling

Reboot the switch and select `ONIE` in the GRUB menu:

```
      Generic (4.6.0-0.rc7.git1.1.fc25.x86_64) 23 (Generic)
      Generic (0-rescue-1c9ab09884c946649fa3e1688040abde) 23 (Generic)
      ONIE
```

Then select `ONIE: Uninstall OS`. This removes the partitions used by the
OS, but keeps ONIE installed, so that a new OS can be installed using
it.

Installing with PXE
-------------------

The instructions below assume that a configured PXE server is already available
on the network and that the installation files are available over HTTP.
However, [other methods][10] are possible.

#### Preparing the Installation

As with the ONIE installation, the extracted contents of the ISO file and the
kickstart file (e.g. `install-pxe.ks`) should all be accessible through an HTTP
server.

To extract the contents from the ISO file, first mount it. Run:

```
$ mount -o loop,ro -t iso9660 /path/file.iso /path/iso/directory
```

And copy the contents over to the HTTP server directory. Run:

```
$ cp -r /path/iso/directory /path/http/server
```

In addition, the kernel executable and the initrd image should be copied
over to the PXE server. Run:

```
$ cp /path/iso/directory/images/pxeboot/{initrd.img,vmlinuz} /tftpboot/directory/
```

Next, edit the auto-install file to point to the HTTP server:

* In the kickstart file, edit the `url` command to point to the
  extracted ISO directory.
* In the preseed file, edit the `mirror/http/hostname` and
  `mirror/http/directory` values to point to the HTTP server and the
  directory within the server, respectively.

Finally, if using Fedora Remix, add the following lines to the file
`/tftpboot/pxelinux.cfg/default` on the PXE server:

```
LABEL MY_LABEL
        kernel directory/vmlinuz
        append initrd=directory/initrd.img inst.ks=http://server/path/install-pxe.ks console=ttyS0,115200n8 modprobe.blacklist=mlxsw_pci
```

Or for Ubuntu:

```
LABEL MY_LABEL
        kernel directory/vmlinuz
        append initrd=directory/initrd.gz console=ttyS0,115200n8 auto=true priority=critical preseed/url=http://server/path/preseed.cfg netcfg/choose_interface=auto modprobe.blacklist=mlxsw_pci
```

#### Performing the Installation

Make sure network boot is enabled in the BIOS (Ctrl+b) and reboot the switch.
Once up, select the recently configured PXE label (e.g. `MY_LABEL`) and the
automated installation should begin.

Once done, the switch reboots into the newly installed system.

Post Installation Steps (Ubuntu Only)
-------------------------------------

After the Ubuntu installation is complete, it is recommended to add
official Ubuntu repositories from which packages can be obtained. See
[this page][16] for more details.

The Ubuntu provided kernel and iproute2 packages might be older than the
latest stable upstream counterparts. Therefore, if new features are
required, it is recommended to update these packages. Please refer to
[Installing a New Kernel page](Installing-a-New-Kernel) for more
information.

Customizing the Installation
----------------------------

As explained above, the installation is automated using auto-install files.
These files can be easily edited to provide different answers during the
installation, and to select different packages to install by default. Please
refer to the official RedHat [kickstart documentation][6] and Ubuntu [preseed
documentation][15] for more info.

For Fedora, it is possible to generate different installation ISOs with a
different package selection by using [mock][11] and [pungi][12] as explained in
[Fedora's wiki][13].

Creating an ONIE-compatible installer from an ISO image is explained in
[ONIE's Github repository][14].

Installing ONIE
---------------

To install ONIE on the switch you might need to access the BIOS (Ctrl+b)
and change the boot order. If the BIOS is password-protected, please 
contact Mellanox global support.

For both methods described below you need the ONIE installation files
which are available [here][17]. Version `r5.0.1410` is used as an
example.

Further information regarding ONIE installation can be found in ONIE's
official documentation located [here][19].

#### Using PXE

Copy the following files to the appropriate place on the PXE server:

```
mlnx_x86-r5.0.1410.vmlinuz
recovery-x86_64-mlnx_x86-r5.0.1410.initrd
```

Create the following PXE label on the server:

```
LABEL ONIE_r5.0.1410
	KERNEL /mlnx_x86-r5.0.1410.vmlinuz
	APPEND /recovery-x86_64-mlnx_x86-r5.0.1410.initrd panic=10 noexec=off console=ttyS0,115200n8 ramdisk_size=1048576 root=/dev/ram boot_reason=embed install_url=file:///lib/onie/onie-updater boot_env=recovery acpi_enforce_resources=no nmi_watchdog=0
```

Make sure the switch is configured to boot from PXE, reboot it and choose
the `ONIE_r5.0.1410` label in the PXE menu.

#### Using a USB Drive

Copy the ISO file (e.g. `onie-recovery-x86_64-mlnx_x86-r5.0.1410.iso`)
to a USB drive. On Linux systems this can be done using the `dd`
utility. On Windows, an application such as [this one][18] is needed.

Connect the USB drive to the switch, make sure the switch is configured
to boot from the USB drive and reboot the switch. When the ONIE menu is
presented choose the `ONIE: Embed ONIE` option to install ONIE on the
switch.

#### Using kexec

If you are currently running Linux with kexec tools, booting into the
recovery image directly from the current operating system might also be
possible.

Download the ISO file to the switch, and issue the following commands:

```
mkdir -p /mnt/cdrom
mount -o loop onie-recovery-x86_64-mlnx_x86-r5.0.1410.iso /mnt/cdrom
kexec -l /mnt/cdrom/vmlinuz --initrd=/mnt/cdrom/initrd.xz --command-line "console=tty0 console=ttyS0,115200n8 boot_env=recovery boot_reason=embed install_url=file:///lib/onie/onie-updater"
kexec -e
```

This should reinstall ONIE.

Troubleshooting
---------------

#### Automatic Module Loading

If the driver is not loaded following a reboot, then it is possible the driver
is not included in the initramfs. To verify that, run:

```
$ lsinitrd /boot/initramfs-$(uname -r).img | grep mlxsw
drwxr-xr-x   2 root     root            0 Feb  3 22:28 usr/lib/modules/4.7.0-0.rc4.git2.2.fc25.x86_64/kernel/drivers/net/ethernet/mellanox/mlxsw
-rw-r--r--   1 root     root        20132 Feb  3 22:28 usr/lib/modules/4.7.0-0.rc4.git2.2.fc25.x86_64/kernel/drivers/net/ethernet/mellanox/mlxsw/mlxsw_core.ko.xz
-rw-r--r--   1 root     root        55976 Feb  3 22:28 usr/lib/modules/4.7.0-0.rc4.git2.2.fc25.x86_64/kernel/drivers/net/ethernet/mellanox/mlxsw/mlxsw_spectrum.ko.xz
-rw-r--r--   1 root     root        18560 Feb  3 22:28 usr/lib/modules/4.7.0-0.rc4.git2.2.fc25.x86_64/kernel/drivers/net/ethernet/mellanox/mlxsw/mlxsw_switchx2.ko.xz
```

If the output is not similar to the above, then the missing drivers must be added
to the initramfs. Assuming `mlxsw_spectrum` is missing, run:

```
$ dracut -f --add-drivers mlxsw_spectrum /boot/initramfs-$(uname -r).img
```

[1]: https://fedoraproject.org/wiki/Remix
[2]: http://pkgs.fedoraproject.org/cgit/rpms/kernel.git/
[3]: https://getfedora.org/
[4]: http://onie.org/
[5]: https://en.wikipedia.org/wiki/Preboot_Execution_Environment
[6]: https://github.com/rhinstaller/pykickstart/blob/master/docs/kickstart-docs.rst
[7]: https://github.com/opencomputeproject/onie/wiki/Quick-Start-Guide
[8]: http://switchdev.mellanox.com/releases/
[9]: https://github.com/opencomputeproject/onie/wiki/Design-Spec-SW-Image-Discovery
[10]: https://github.com/rhinstaller/pykickstart/blob/master/docs/kickstart-docs.rst#install
[11]: https://fedoraproject.org/wiki/Mock?rd=Subprojects/Mock
[12]: https://fedorahosted.org/pungi/wiki/PungiDocs/RunningPungi
[13]: https://fedoraproject.org/wiki/How_to_create_a_Fedora_install_ISO_for_testing
[14]: https://github.com/opencomputeproject/onie/blob/master/contrib/debian-iso/README.md
[15]: https://help.ubuntu.com/lts/installation-guide/armhf/apbs02.html
[16]: https://help.ubuntu.com/community/Repositories/CommandLine
[17]: http://switchdev.mellanox.com/onie/
[18]: https://rufus.akeo.ie/
[19]: https://opencomputeproject.github.io/onie/design-spec/x86_recovery.html