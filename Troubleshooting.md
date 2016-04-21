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