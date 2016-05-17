The operating system shipped with the switch is a [Fedora Remix][1] with a
[Rawhide kernel][2], which tracks the `mainline` tree. Refer to the
[Installing a New Kernel document](Installing-a-New-Kernel) for more
information regarding kernel versioning. It is possible to use other Linux
distributions, including unmodified Fedora, which is available [here][3].

By default, the switch comes pre-installed with [ONIE][4], which "defines an
open 'install environment' for bare metal network switches". However, [PXE][5]
installation is also possible. This document describes both
methods.

**Note:** Installing using PXE will remove ONIE, which might be required by
other operating systems. Re-installing ONIE is not supported.

#### Table of Contents

1. [Getting the Installation Files](#installation_files)
2. [Default Credentials](#creds)
3. [Installing Using ONIE](#onie)
  1. [Preparing the Installation](#onie_prepare)
  2. [Performing the Installation](#onie_perform)
  3. [Uninstalling](#onie_uninstall)
4. [Installing Using PXE](#pxe)
  1. [Preparing the Installation](#pxe_prepare)
  2. [Performing the Installation](#pxe_perform)
5. [Customizing the Installation](#custom_install)

<a name="installation_files"/>
Getting the Installation Files
------------------------------

The installation files are available [here][8] and are indexed by the kernel
version used. Refer to the [Overview document](Overview) for a list of features
by version.

The following files are included in the provided tarball:

1. An ISO file of the Fedora Remix.
2. A [kickstart][6] file to automate the installation.
3. An ONIE installer of the Fedora Remix, if using ONIE.
4. A matching firmware binary.

<a name="creds"/>
Default Credentials
-------------------

**User:** root
**Password:** switchdevftw

The root password can be easily changed by editing the `rootpw` command in the
kickstart file. It's highly recommended to do so!

<a name="onie"/>
Installing Using ONIE
---------------------

The ONIE project describes a variety of [installation options][7]. This section
describes an installation using an HTTP server accessible via the management
port on the switch.

<a name="onie_prepare"/>
### Preparing the Installation
The extracted contents of the ISO file, the ONIE installer and the kickstart
file (e.g. `install-onie.ks`) should all be accessible via an HTTP server.

To extract the contents from the ISO file, first mount it:

```
$ mount -o loop,ro -t iso9660 /path/file.iso /path/iso/directory
```

And copy to contents over to the HTTP server directory:

```
$ cp -r /path/iso/directory /path/http/server
```

Finally, edit the `url` command in the kickstart file to point to the
extracted ISO directory.

**Note:** The ONIE installer assumes the kickstart file is named
`install-onie.ks` and that it's placed in a directory called `ks`, placed
next to the ONIE installer. For example:

```
├── ks
│   ├── install-onie.ks
├── mlxsw-4.6.0-0.rc7.git1.1-ONIE-installer.bin
```

<a name="onie_perform"/>
### Performing the Installation

Reboot the switch and in GRUB menu choose `ONIE: Resuce`, as the [discovery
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

In ONIE prompt type:

```
ONIE:/ # onie-nos-install http://server/provided-ONIE-installer.bin
```

From this point on the installation is completely automatic. Once it's done the
switch will reboot into the newly installed system.

<a name="onie_uninstall"/>
### Uninstalling

Reboot the switch and in GRUB menu choose `ONIE`:

```
      Generic (4.6.0-0.rc7.git1.1.fc25.x86_64) 23 (Generic)
      Generic (0-rescue-1c9ab09884c946649fa3e1688040abde) 23 (Generic)
      ONIE
```

And then `ONIE: Uninstall OS`. This will remove the partitions used by the
OS, but will keep ONIE installed, so that a new OS can be installed using
it.

<a name="pxe"/>
Installing Using PXE
--------------------

The instructions below assume that a configured PXE server is already available
on the network and that the installation files are available over HTTP.
However, [other methods][10] are possible.

<a name="pxe_prepare"/>
### Preparing the Installation

As with the ONIE installation, the extracted contents of the ISO file and the
kickstart file (e.g. `install-pxe.ks`) should all be accessible via an HTTP
server.

To extract the contents from the ISO file, first mount it:

```
$ mount -o loop,ro -t iso9660 /path/file.iso /path/iso/directory
```

And copy to contents over to the HTTP server directory:

```
$ cp -r /path/iso/directory /path/http/server
```

In addition, the kernel executable and the initrd image should be copied
over to the PXE server:

```
$ cp /path/iso/directory/images/pxeboot/{initrd.img,vmlinuz} /tftpboot/directory/
```

Next, edit the `url` command in the kickstart file to point to the extracted ISO
directory.

Finally, add the following lines to the `/tftpboot/pxelinux.cfg/default` file
on the PXE server:

```
LABEL MY_LABEL
        kernel directory/vmlinuz
		append initrd=directory/initrd.img inst.ks=http://server/path/install-pxe.ks console=ttyS0,115200n8 modprobe.blacklist=mlxsw_pci
```

<a name="pxe_perform"/>
### Performing the Installation

Make sure network boot is enabled in the BIOS (Ctrl+b) and reboot the switch.
Once up, choose the recently configured PXE label (e.g. `MY_LABEL`) and the
automated installation will begin.

Once done, the switch will reboot into the newly installed system.

<a name="custom_install"/>
Customizing the Installation
----------------------------

As explained above, the installation is automated using kickstart files. These
can be easily edited to provide different answers during the installation, as
well as to select different packages to install by default. Please refer to the
official [kickstart documentation][6] for more info.

To generate different ISOs with a different package selection it's possible to
use [mock][11] and [pungi][12] as explained in [Fedora's wiki][13].

Creating an ONIE compatible installer from an ISO image is explained in
[ONIE's Github repository][14].

[1]: https://fedoraproject.org/wiki/Remix
[2]: https://fedoraproject.org/wiki/Releases/Rawhide
[3]: https://getfedora.org/
[4]: http://onie.org/
[5]: https://en.wikipedia.org/wiki/Preboot_Execution_Environment
[6]: https://github.com/rhinstaller/pykickstart/blob/master/docs/kickstart-docs.rst
[7]: https://github.com/opencomputeproject/onie/wiki/Quick-Start-Guide
[8]: https://brokenlink1234.broken
[9]: https://github.com/opencomputeproject/onie/wiki/Design-Spec-SW-Image-Discovery
[10]: https://github.com/rhinstaller/pykickstart/blob/master/docs/kickstart-docs.rst#install
[11]: https://fedoraproject.org/wiki/Mock?rd=Subprojects/Mock
[12]: https://fedorahosted.org/pungi/wiki/PungiDocs/RunningPungi
[13]: https://fedoraproject.org/wiki/How_to_create_a_Fedora_install_ISO_for_testing
[14]: https://github.com/opencomputeproject/onie/blob/master/contrib/debian-iso/README.md
