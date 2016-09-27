##### Table of Contents
1. [Hardware Messages Monitoring](#hardware_messages_monitoring)

<a name="hardware_messages_monitoring"/>
Hardware Messages Monitoring
----------------------------

The driver communicates with the device using Ethernet packets called [Ethernet
Management Datagrams (EMADs)][1]. Since kernel 4.8 it is possible to monitor all
messages sent between the driver and the device using a kernel tracepoint called
`devlink:devlink_hwmsg`.

Using a simple Python script called `devlink-hwmsg.py` it is possible to hook on
the tracepoint and convert the generated events into a PCAP file. The script can
be found in the following repository:

```
switch$ git clone https://github.com/jpirko/hwmsg_tracing.git
```

For an easier view, Wireshark can be used:

```
laptop$ ssh switch sudo ~/hwmsg_tracing/devlink-hwmsg.py | wireshark -k -i -
```

In case `devlink-hwmsg.py` complains about a missing `tracepoint` object, then
make sure to update the `python-perf` package to at least version 4.8. An
adequate version is currently available via [Koji][2]:

```
switch$ dnf install https://kojipkgs.fedoraproject.org//packages/kernel/4.8.0/0.rc7.git4.1.fc25/x86_64/python-perf-4.8.0-0.rc7.git4.1.fc25.x86_64.rpm -y
```

Also, make sure that `devlink` module is loaded before running the script.

[1]: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/commit/?id=4ec14b7634b298186f18f65d959354dc3c60e02c
[2]: http://koji.fedoraproject.org/koji/
