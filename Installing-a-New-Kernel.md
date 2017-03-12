##### Table of Contents

1. [The Kernel Development Process](#kernel_dev)
2. [Updating Fedora Kernel Using `dnf`](#fedora_update_dnf)
  1. [Using Rawhide Kernels](#rawhide_kernel)
3. [Updating Ubuntu Kernel](#ubuntu_update)
4. [Building Kernels From Source](#build_kernel)
  1. [Kernel Options](#kernel_options)
5. [Installing `iproute2`](#iproute2)
  1. [Installing from Source](#iproute2_source)
6. [Further Resources](#resources)

<a name="kernel_dev"/>
The Kernel Development Process
------------------------------

Knowing what to expect from each new kernel version requires understanding
the kernel's development process. The [netdev-FAQ][1] in the
kernel's documentation already does a good job explaining that:

```
Each new release starts off with a two week "merge window" where the main
maintainers feed their new stuff to Linus for merging into the mainline tree.
After the two weeks, the merge window is closed, and it is called/tagged "-rc1".
No new features get mainlined after this -- only fixes to the rc1 content are
expected.  After roughly a week of collecting fixes to the rc1 content, rc2 is
released.  This repeats on a roughly weekly basis until rc7 (typically;
sometimes rc6 if things are quiet, or rc8 if things are in a state of churn),
and a week after the last vX.Y-rcN was done, the official "vX.Y" is released.

Relating that to netdev:  At the beginning of the 2-week merge window, the
net-next tree will be closed - no new changes/features.  The accumulated new
content of the past ~10 weeks will be passed onto mainline/Linus via a pull
request for vX.Y -- at the same time, the "net" tree will start accumulating
fixes for this pulled content relating to vX.Y
...

Shortly after the two weeks have passed (and vX.Y-rc1 is released), the tree for
net-next reopens to collect content for the next (vX.Y+1) release.
...

The "net" tree continues to collect fixes for the vX.Y content, and is fed back
to Linus at regular (~weekly) intervals.  Meaning that the focus for "net" is on
stabilization and bugfixes.

Finally, the vX.Y gets released, and the whole cycle starts over.
```

The aforementioned [`net-next` tree][2] is the git repository to which
new features in the driver and networking infrastructure are submitted
before showing up in the [`mainline` tree][3]. Similarly, the [`net`
tree][4] accumulates related fixes. After each `mainline` kernel is
released, it is considered stable, and while the mainline kernel keeps
getting new features, the [`stable` tree][9] gets only bugfixes during
its lifetime, which usually lasts for 2-3 months. See [this page][10]
for more information about Linux kernel releases.

<a name="fedora_update_dnf"/>
Updating Fedora Kernel Using `dnf`
----------------------------------

The Linux distribution shipped with the switch is a [Fedora Remix][5]
with a Fedora kernel, which tracks the Linux `stable` tree. The Fedora
kernel team keeps updating the [kernel package][21] with both bugfixes
and newer stable versions using the [`fedora`][11] and [`updates`][12]
package repositories.

To update to a newer Fedora kernel, use the [`dnf`][8] tool, which is
the package manager used in the Fedora project. It allows managing and
updating different packages, including the kernel.

To update the kernel, run:

```
$ dnf update kernel
$ reboot
```

Stable kernels can be obtained from several other places:
* From the `linux-stable` tree by [building it from source](#build_kernel).
* From an unofficial [package repository][13] for vanilla
kernels.

**Note:** The features described in these documents refer to the `mainline`
tree. Not all features are present in stable kernels. Refer to the
[Overview](Overview) page for features by version.

<a name="rawhide_kernel"/>
#### Using Rawhide Kernels

[Rawhide][6] [kernels][7] are built by the Fedora kernel team on an almost daily
basis and track the `mainline` tree.  Using the `mainline` tree provides the
best balance between new features and stability. Keep in mind that new features
were already present in the `net-next` tree for a few weeks prior to their
inclusion in `mainline`.

To install a Rawhide kernel, the following `dnf` package repository is
needed:

```
$ dnf config-manager --add-repo=http://alt.fedoraproject.org/pub/alt/rawhide-kernel-nodebug/fedora-rawhide-kernel-nodebug.repo
```

Then, run the following commands to update to the Rawhide kernel:

```
$ dnf update kernel
$ reboot
```

<a name="ubuntu_update"/>
Updating Ubuntu Kernel
----------------------

The [Ubuntu kernel team][21] creates on a daily basis various [mainline
kernel builds][23] packages that can be used to update the kernel on
your Ubuntu machine. The various packages can be downloaded from
[here][24], and installed according to the instructions [here][23].

<a name="build_kernel"/>
Building Kernels From Source
----------------------------

As mentioned above, bug fixes sent to the `net` tree are sent on a weekly basis
to the `mainline` tree. However, if a critical bug is found and a fix is not
yet available in `mainline`, it is possible to apply the patch on the currently
running kernel.

The following instructions refer to the Fedora Rawhide kernel. However, the same
instructions apply for upstream kernels.

Clone the [Fedora kernel git tree][14]. Run:

```
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/jwboyer/fedora.git
$ cd fedora
```

Determine the version of the currently running kernel. Run:

```
$ uname -r
4.6.0-0.rc3.git1.1.fc25.x86_64
```

Check out the tag corresponding to the kernel version. Run:

```
$ git checkout -b some-branch kernel-4.6.0-0.rc3.git1.1.fc25
```

Assuming the patch to apply is called `0001-mlxsw-Bug-fix.patch`, copy it to the
kernel directory and apply it. Run:

```
$ cp ~/0001-mlxsw-Bug-fix.patch .
$ git am 0001-mlxsw-Bug-fix.patch
```

Copy the configuration file to the kernel directory and start compiling. Run:

```
$ cp fedora/configs/kernel-<version>-<arch>.config .config
$ make -j`nproc`
```

**Note:** This configuration file includes debug options and is mainly meant to
be used until the bug fix appears in `mainline`. Alternatively, the existing
configuration file located at `/boot/config-$(uname -r)` can be used.

It is useful to edit the `CONFIG_LOCALVERSION` value in the `.config` file and give
it some indicative name to differentiate it from other kernels on the system.

Finally, install the kernel and associated modules. Run:

```
$ make modules_install && make install
$ reboot
```

<a name="kernel_options"/>
#### Kernel Options

In case a configuration file isn't already available, then it needs to be
created manually. Run:

```
$ make menuconfig
```

At minimum, the following configuration options should be set:

```
CONFIG_NET_SWITCHDEV=y
CONFIG_NET_DEVLINK=y
CONFIG_MLXSW_CORE=m
CONFIG_MLXSW_CORE_HWMON=y
CONFIG_MLXSW_PCI=m
CONFIG_MLXSW_SWITCHX2=m
CONFIG_MLXSW_SPECTRUM=m
CONFIG_MLXSW_SPECTRUM_DCB=y
CONFIG_LEDS_MLXCPLD=m
CONFIG_NET_CLS=y
CONFIG_NET_CLS_ACT=y
CONFIG_NET_ACT_MIRRED=m
CONFIG_NET_CLS_MATCHALL=m
CONFIG_NET_L3_MASTER_DEV=y
CONFIG_NET_VRF=m
```

<a name="iproute2"/>
Installing `iproute2`
---------------------

`iproute2` is the recommended set of utilities for Linux networking
configuration. A new version is [released][19] together with official releases
of the Linux kernel (e.g. 4.5, 4.6). In turn, these releases are packaged by
the different distributions and made available via package managers (such as
`dnf`).

Therefore, if a release candidate is used (e.g. 4.6-rc5), its matching
`iproute2` release is still in development and only available from [source][20].
Unless features from this release are needed, it's perfectly fine to use the
latest official release.

<a name="iproute2_source"/>
#### Installing from Source

Clone the `iproute2` repository:

```
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/shemminger/iproute2.git
```

Compile and install:

```
$ cd iproute2/
$ make && make install
```

**Note:** When using a `net-next` kernel the `net-next` branch should be used.

<a name="resources"/>
Further Resources
-----------------

1. [A Guide To The Kernel Development Process][15]
2. [Building a custom kernel][16]
3. [Building and adding patches to the Fedora kernel][17]
4. [Grabbing kernel patches from mailing lists and the internet][18]

[1]: https://www.kernel.org/doc/Documentation/networking/netdev-FAQ.txt
[2]: https://git.kernel.org/cgit/linux/kernel/git/davem/net-next.git/
[3]: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/
[4]: https://git.kernel.org/cgit/linux/kernel/git/davem/net.git/
[5]: https://fedoraproject.org/wiki/Remix
[6]: https://fedoraproject.org/wiki/Releases/Rawhide
[7]: https://fedoraproject.org/wiki/RawhideKernelNodebug
[8]: http://dnf.readthedocs.org/en/latest/
[9]: https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/
[10]: https://kernel.org/category/releases.html
[11]: https://fedoraproject.org/wiki/Repositories#The_fedora_repository
[12]: https://fedoraproject.org/wiki/Repositories#The_updates_repository
[13]: https://fedoraproject.org/wiki/Kernel_Vanilla_Repositories
[14]: https://git.kernel.org/cgit/linux/kernel/git/jwboyer/fedora.git/
[15]: https://www.kernel.org/doc/Documentation/development-process/
[16]: https://fedoraproject.org/wiki/Building_a_custom_kernel
[17]: http://www.labbott.name/blog/2015/12/17/building-and-adding-patches-to-the-fedora-kernel/
[18]: http://www.labbott.name/blog/2015/12/15/grabbing-kernel-patches-from-mailing-lists-and-the-internet/
[19]: https://www.kernel.org/pub/linux/utils/net/iproute2/
[20]: https://git.kernel.org/cgit/linux/kernel/git/shemminger/iproute2.git/
[21]: https://fedoraproject.org/wiki/Kernel
[22]: https://wiki.ubuntu.com/KernelTeam
[23]: https://wiki.ubuntu.com/Kernel/MainlineBuilds
[24]: http://kernel.ubuntu.com/~kernel-ppa/mainline
