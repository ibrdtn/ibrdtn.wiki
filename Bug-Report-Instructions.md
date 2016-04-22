# Bug report

 * If you found a bug, please include *daemon version*, *daemon logs* and *configuration* to your report.
 * If the found bug is reproducible, then please include a *short description* of what you done to cause the bug.
 * If you found a dead-lock, a stack trace of the locked state is very helpful. To generate that follow the instruction in section "Stack traces".
 * If you found a crash situation, a stack trace of the crash is very helpful. To generate that follow the instruction in section "Stack traces".

Bug reports or mad behavior should reported on [Github's Issue tracker](https://github.com/ibrdtn/ibrdtn/issues).

## Daemon version

To investigate a bug-report the daemon version is very important. Since there are a lot of versions out there, the complete version string of the daemon is necessary. So please run this command and include that in your report.


    $ dtnd --version
    IBR-DTN version: 0.11.0 (build e9f1e7b)

## Debug symbols

Debug symbols are necessary to make a stack trace readable. The method to get the right debug symbols depends on the method you installed (and compiled) your daemon.

### Using debian/ubuntu packages

To generate a stack trace of a daemons crash, it is necessary to install the debug symbols and the gdb with this command:


    sudo apt-get install ibrdtnd-dbg ibrdtn1-dbg ibrcommon1-dbg gdb

### Compiled using GIT

If the software is compiled from sources, it is necessary to include the debug symbols in the build. In the GIT repository is a configure-dev script which configures the build to include debug symbols.

First clean the workspace with:


    make clean

Then compile the daemon with these steps:


    ./configure-dev <your-custom-configure-options>
    make


## Stack traces

To generate readable stack traces of the daemon, the debug symbols must generated and installed.
Read section "Debug symbols" to get the right instruction for your case.

### Freeze / Dead-lock

If the daemon freezes you can attach a gdb and generate a stack trace with this commands.


    gdb --pid `pidof dtnd`
    
    (gdb) set pagination off
    (gdb) set logging on
    (gdb) t a a bt
    ...
    (gdb) set logging off
    (gdb) quit

After that, there exists a gdb.txt file in your directory which should included in the bug report.

### Crash

Before the daemon is started, it is necessary to raise the ulimit for core dumps.


    ulimit -c unlimited

If the daemon crashs, there should be a core file (named core or core.xxx). If there is that file, the stack trace can be examinated with gdb like this... (replace <corefile> with the available core file).


    gdb --core <corefile> dtnd
    
    (gdb) set pagination off
    (gdb) set logging on
    (gdb) bt
    ...
    (gdb) t a a bt
    ...
    (gdb) set logging off
    (gdb) quit

After that, there exists a gdb.txt file in your directory which should included in the bug report.