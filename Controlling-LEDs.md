##### Table of Contents
1. [Preparation](#port_mirroring)
2. [Controlling LEDs](#controlling_leds)
  1. [Controlling LEDs Brightness](#controlling_led_brighness)
  2. [LEDs Triggers](#leds_triggers)
3. [Further Resources](#resources)

<a name="preparation"/>
Preparation
-----------

The `leds-mlxcpld` kernel module is in charge of providing standard sysfs access
to the LEDs on Mellanox switches. Hence, in order to control the leds, one must
make sure that the module is compiled and loaded.

To make sure that module is compiled, the `CONFIG_LEDS_MLXCPLD` config should be
enabled.

To verify whether the module is loaded, the following command can be used:

```
$ lsmod | grep leds-mlxcpld
```

If the module is not loaded, it can be loaded via the command:

```
$ modprobe leds-mlxcpld
```

When installing the provided ISO file according to the [instructions][3], the
module will be automatically loaded on boot via
`/etc/modules-load.d/mlxleds.conf`.

<a name="controlling_leds"/>
Controlling LEDs
----------------

To control the LEDs' status from user space, the sysfs interface can be used.
For every LED and every color, there exist a directory named:

```
/sys/class/leds/<driver>:<LED name>:<LED color>
```

For example, on a Spectrum machine, the following directories are created:

```
$ ls /sys/class/leds/
mlxcpld:fan1:green
mlxcpld:fan1:red
mlxcpld:fan2:green
mlxcpld:fan2:red
mlxcpld:fan3:green
mlxcpld:fan3:red
mlxcpld:fan4:green
mlxcpld:fan4:red
mlxcpld:psu:green
mlxcpld:psu:red
mlxcpld:status:green
mlxcpld:status:red

```

<a name="controlling_led_brighness"/>
#### Controlling LEDs Brightness

Controlling or querying the brightness of a specific LED and color can be done
via the `<LED dir>/brightness` file. This file contains integer values that vary
from 0 to `<LED dir>/max_brightness` value.

For example, to set the `status` LED to be green, the following commands can be
used:

```
$ cd /sys/class/leds
$ echo 0 > mlxcpld\:status\:red/brightness
$ cat mlxcpld\:status\:green/max_brightness > mlxcpld\:status\:green/brightness
```

<a name="leds_triggers"/>
#### LEDs Triggers

The kernel LEDs infrastructure allows connecting certain LEDs to certain
triggers. To control a LED trigger, the `<LED dir>/trigger` file can be used.

To list all available triggers, use the command:

```
$ cat <LED dir>/trigger
```

For example, to make a led blink, the `timer` trigger can be used. Once the
following command is ran:

```
$ echo timer > <LED dir>/trigger
```

the files `delay_on` and `delay_off` are added under `<LED dir>`. With those
two files, it is possible to set the LED frequency and duty-cycle, as the
`delay_on` sets the number of miliseconds that the LED will be in ON state, and
the `delay_off` sets the number of miliseconds that the LED will be in OFF
state. Hence, the total frequency is `1.0/(delay_on + delay_off) KHz`.

**Note**: To use the timer trigger, one must make sure that the `ledtrig-timer`
module is loaded. In the provided `.iso` file, the module is loaded on startup.

<a name="resources"/>
Further Resources
-----------------

1. [LEDs class documentation in kernel source tree][1]
2. [leds-mlxcpld documentation in kernel source tree][2]

[1]: https://www.kernel.org/doc/Documentation/leds/leds-class.txt
[2]: https://www.kernel.org/doc/Documentation/leds/leds-mlxcpld.txt
[3]: Installation.md
