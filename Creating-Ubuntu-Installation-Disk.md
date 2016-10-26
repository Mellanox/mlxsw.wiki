##### Table of Contents
1. [About This Page](#about)
2. [Build Machine](#build_machine)
  1. [Good things to know](#good_to_know)
  2. [Known problems/limitations of the resulting images](#known_problems)
  3. [Problems related to missing Account-Id](#accountid_problems)
3. [Building the ONIE Image](#building_onie_image)
4. [Configuring the Naming of the Ports](#port_naming)
5. [Further Resources](#resources)

<a name="about"/>
About This Page
---------------

_This page was created by Cannonical, describing the process they went through
for creating an Ubuntu ISO containing Mellanox Switchdev_

Ubuntu Core 16 and classic Ubuntu Server 16.10 will come with Mellanox SwitchDev
enabled by default. The following is a set of instructions on what we did to
enable additional kernel functionality by creating a kernel snap and how to
produce an Ubuntu Core image that is compatible with the ONIE bootloader.

The purpose of this document is to walk you through on how to setup your machine
to build a Ubuntu-Core Kernel Snap with SwitchDev enabled, build the Kernel
snap, create an Ubuntu-Core image with the kernel snap, and finally, installing
the image on the switch using ONIE. This document will go over all the required
tools, and locations to download and install the required tools. The only
prerequisite for the switch is that it has the latest firmware installed before
you start. Currently, MST does not work on Ubuntu-Core. If you need to update
the firmware, you need to boot the switch into an OS that allows to install MST.
I am going to look into seeing if this is possible to turn it into a Snap so
that in the future MST can run on Ubuntu-Core.

<a name="build_machine"/>
Build Machine
-------------

The build machine can either be a physical Ubuntu machine, or VM. The minimum
requirements are Ubuntu 16.04 LTS and at least 2GB of RAM and 15GB of storage.
The more cores you have the better, but a dual core will work, just take longer
to compile everything.

First thing you need to do is install Ubuntu 16.04 LTS on a machine. For
information on this, please follow the Installation Guide found [here][1]. 
Once the base machine is setup, run the following to update it and install any
upgrades that are required:

```
sudo apt update && sudo apt upgrade -y
```
Reboot if a new kernel is installed.

Now we can start the building process:

```
apt install snapcraft build-essential libssl-dev bc kpartx
mkdir ~/mlnx-kernel
cd ~/mlnx-kernel
```

Download the Kernel source for Yakkety. It has switchdev already enabled and a
built in `snapcraft.yaml` file that only needs minor revising to make work.

```
git clone git://kernel.ubuntu.com/ubuntu/ubuntu-yakkety.git

cd ubuntu-yakkety
vi snapcraft.yaml

name: yakkety-kernel
version: 4.8.0
summary: Yakkety kernel for snappy
description: This is the generic yakkety snapped kernel, with SwitchDev enabled.
type: kernel

parts:
  kernel:
    plugin: kernel
    source: .
    source-type: git
    kdefconfig: ['--makefile=debian/snapcraft.mk', 'branch=master','flavour=generic', 'config']
    kconfigs:
      - CONFIG_LOCALVERSION="-ubuntu-core"
      - CONFIG_DEBUG_INFO=n
    kernel-image-target: bzImage
```

Make sure you have build-essential, libssl-dev and bc installed.

Run **snapcraft** to build the kernel snap:

```
snap
```

Go grab some lunch, it will take about an hour or so to build.
If you don’t have Snapcraft installed, type `sudo apt install snapcraft`.


<a name="build_ubuntu_image"/>
Building the Ubuntu-Core Image
------------------------------

Once it is complete, you will have the completed snap in the mlnx-kernel
directory. We now need to build our image. 

Next, we have to build a key and an assertion file to build the Ubuntu-Core
image.

The first step we have to generate a key pair for the developer

```
snap create-key default
```

This will ask you for a password to protect the key and will take some time to
finish (it's creating a 4096 bit long key, so needs some entropy, I usually do
this step while the Kernel is building since by the time the kernel is done 
building, the key will be ready). If you want to speed it up install rng-tools:

```
sudo apt install rng-tools
```

You can see the new key via

```
snap keys
```

Next we have to upload the key itself to the store for the Ubuntu One account
we’re working with. Please make sure you have `snapcraft` version 2.17 or later
installed for this.

```
snapcraft register-key
```

This operation might fail with `“Error fetching account information from store:
403 Forbidden”`. In such case refer to the bottom of this document.

Now the key is registered with the store and we can continue with the actual
image building. To build an image it is now required to have a signed model
assertion. You can create one like this:

```
cat << EOF > pc-model.json
{
  "type": "model",
  "authority-id": "<your account id>",
  "brand-id": "<your account id>",
  "series": "16",
  "model": "pc",
  "architecture": "amd64",
  "gadget": "pc",
  "kernel": "yakkety-kernel_4.8.0_amd64.snap",
  "timestamp": "$(date -Iseconds --utc)"
}
EOF
```

You have to replace `<your account id>` with your account id. You will find 
your account-id when you open `https://myapps.developer.ubuntu.com/dev/account/`
while you’re logged in. Just copy the value of the field `Account-Id`. For 
missing `Account-Id` refer to the Problems related to missing `Account-Id` 
section of this document. 
Now you have to sign the model assertion with your key:

```
cat pc-model.json | snap sign -k default >pc.model 2>&1
```

This will ask you for the password you used on key creation to secure the key.

And finally you can create your image now

```
snap install --edge --devmode ubuntu-image
sudo /snap/bin/ubuntu-image -c edge -o mlnx-snappy.img --extra-snaps \ yakkety-kernel_4.8.0_amd64.snap pc.model
```

You can include specific snaps by default in the image by using the
`--extra-snaps` argument.

<a name="good_to_know"/>
#### Good things to know:

* On the first boot you have to sign in with a valid Ubuntu One account to make
use of the device.
* Console-conf will download the ssh key registered with your Ubuntu One account
and configure it so you can log into the device via `ssh <account name>@<device
address>` without a password
* There is no default ubuntu user anymore but you can use `sudo passwd $USER` to
set a password in case you need a local console login.

<a name="known_problems"/>
#### Known problems/limitations of the resulting images:

* You need a monitor or a serial cable plugged to the device to be able to go
through the first use setup process handled by console-conf
* The error `model assertion timestamp outside of signing key validity` that can
occur during creating a new image means that the model assertion has been
created (the timestamp field) before the key has been registered.

<a name="accountid_problems"/>
#### Problems related to missing Account-Id

The `Account-Id` field might be missing for a people who do not have a single 
snap ever created. In such cases there are two things that will happen, i.e. two
errors will disturb the process described in this document:
* There will be `Error fetching account information from store: 403 Forbidden`
during the registration of the key (`bin/snapcraft` register-key)
* It will not be possible to fill-out the model `.json` due to the requirement 
of providing the `Account-Id`

In order to get things right a bogus snap must be created. To achieve it from 
https://myapps.developer.ubuntu.com (logged in via sso) Top Bar >
‘New Snap’ > Snap Name > ‘FirstNameLastName-Test’ > Mark as private >
‘Register and proceed’. Now the `Account-Id` shall be visible.

This will create the `mlnx-snappy.img` which we will use to build the ONIE
install image from.


<a name="building_onie_image"/>
Building the ONIE Image
-----------------------
I used a script that is partially from the ONIE github repository
([http://onie.org]). I have a copy of these scripts on my personal Launchpad. 
You can use `bzr` to clone this on your build machine.

```
sudo apt install bzr
bzr branch lp:~wililupy/+junk/snappy-onie-lp
```

Inside the `installer/` directory, there is a `installer.conf` file. This file 
tells the `mksnappyonieinstaller.sh` script what platform the image is for. You
need to modify this for the Mellanox switch. All you have to do is go in and 
comment out all the other platforms, and then uncomment just the Mellanox 
settings so it looks like this:

```
######### Mellanox #########
DEFAULT_GRUB_SERIAL_COMMAND="serial --port=0x3f8 --speed=115200 --word=8
--parity=no --stop=1"
linux_conosle0=tty0
linux_console1=ttyS0,115200n8
installer=mlnx_x86
```

Now, in the root directory of snappy-onie-lp, there is a `mksnappytgz.sh` file.
Modify this file to use the `mlnx-snappy.img` file by modifying the entry below:

```
IMG=mlnx-snappy.img
```

Next, run `sudo blkid` and verify your next free loopx value. Place this in the
`LOOP=` variable.
Now move the `mlnx-snappy.img` file into the snappy-onie-lp directory and then 
run

```
sudo ./mksnappytgz.sh
```

Once that completes, then you run 

```
sudo ./mksnappyonieinstaller.sh
```

The output will be a file called `onie-installer-mlnx_x86.bin` that is about 
`135MB` in size. Place this file on your TFTP server or whatever server you use
to install images with ONIE. Boot up the switch, and select `ONIE: Rescue`.

![alt tag](onie_rescue.png)

Once the system boots up and tells you to “Please press Enter to activate this
console” Press enter and type the following to install the image:

```
install_url http://ip.address.of.server/path/to/onie-installer-mlnx_x86.bin
```

After a few moments, the system installs the image and reboots into Ubuntu-Core.

<a name="port_naming"/>
Configuring the Naming of the Ports
-----------------------------------

Login to the system with your ssh key that you installed onto the device after
first boot and  type `ip a` you will see 35 network devices, however they are
named lo `ens0`, `ens6`, and  `eth0-31` and some are not in order to the front 
panel. You need to setup the udev rules so that the switch programmer knows what
port is what correctly. 

First, you need to get the switch id. To do that, run

```
ip link show eth8 | grep switchid
```

The value after switchid is what you need for the udev rule. Next, create the
`10_custom.rules` in `/etc/udev/rules.d/` and enter the following:

```
SUBSYSTEM=="net", ACTION=="add", ATTR{phys_switch_id}=="switchid", \       
  ATTR{phys_port_name}!="", NAME="sw1$attr{phys_port_name}"
```

Save the file, and reboot the switch. When it comes back up, run `ip a` again
and you will have the correct names that coincide with the front panel, i.e.
`sw1p1` is port 1 on the front panel and `sw1p32` is port 32. 

You can use the `ip` command to manage the interfaces, and even set up static
network configurations in the `/etc/network/interfaces` file.

<a name="resources"/>
Further Resources
-----------------

1. [Ubuntu Desktop Installation][1]
2. [Switch Port Configuration][2]

[1]: http://www.ubuntu.com/download/desktop/install-ubuntu-desktop
[2]: Switch-Port-Configuration.md
