## Frequently Asked Questions

### How to create a bug-report
See [here](/wiki:docs/bug-report/).

### Cannot bind socket
*ERROR ApiServer: cannot bind socket with address [::1]:4550*

Make sure no other instance of dtnd is running. If you installed the packages from the repositories, on Debian-like system you can stop it by ` service ibrdtnd stop ` (as root or using sudo)

### ERROR IPNDAgent: join failed on wlan0; 99: setsockopt()
From the mailing list (https://mail.ibr.cs.tu-bs.de/pipermail/ibr-dtn/2014-February/000623.html):

_It seems, this error message is too scary. Try to replace "ERROR" with "WARNING" and read it again. Feels better? Normally the "99: setsockopt()" can be ignored. Discovery should still work._
 
_This messages is just related to IPv6 and should not concern you, when you use IPv4. So, if everything works: Relax! Otherwise, can you describe, what kind of problems you have? Do nodes not discover each other? Or something else?_

### WARNING: bundle rejected: bundle has expired

The clocks of both nodes must be in sync in order process bundles properly. You have two options:

1. Synchronize the clock manually or using NTP
2. Enable the built-in DT-NTP for automatic time-synchronization

On the first node this options have to be set in the ibrdtnd.conf:


    time_reference = yes
    time_discovery_announcements = yes

On the second (and all others) these options are required:


    time_reference = no
    time_synchronize = yes

# Troubleshooting

----

*Problem:* I always get "WARNING: bundle has been rejected: bundle is expired".

*Solution:* Be sure the clocks on both systems are in sync, otherwise the deamon will reject the bundles. 
If, for whatever reason, it is not possible to synchronize the clocks, here are two solutions:
 * Use the option `--badclock` to assume a badclock and use AgeBlock. Start the daemon like this: `user@host1:~$ dtnd -i eth0 --badclock`
 * If your machines use different timezone, use the timezone parameter in the configuration file.

----

*Problem:* The daemon quits, saying "dtnd: error while loading shared libraries: libibrcommon-0.8.so.1: cannot open shared object file: No such file or directory"

*Solution:* If you compiled from source, simply copy the missing library to `/usr/lib`: 

    sudo cp [repository path]/ibrcommon/ibrcommon/.libs/libibrcommon-0.8.so.1 /usr/lib