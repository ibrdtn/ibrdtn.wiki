# HOWTO: Cross-Compile IBR-DTN
Since IBR-DTN is designed to run on embedded systems, it suggests itself providing help how to cross-compile IBR-DTN. This how-to is partly adapted from [here](https://wiki.ubuntu.com/ARM/RootfsFromScratch/QemuDebootstrap). Therefore, this tutorial uses Ubuntu-Linux as the host operating system.

The first thing you need to do is installing the package `ubuntu-dev-tools`. This package provides a wrapper for `debootstrap`. Set up the root system:

    mk-sbuild --arch [architecture] [release]

(If you don't want to use mk-sbuild, [here](https://wiki.ubuntu.com/ARM/RootfsFromScratch/QemuDebootstrap#debootstrap) is described how to do the same with `debootstrap`.)


Replace `[archtitecture]` by your desired architecture, for example

|| `armel` || ARM, little endian ||
|| `armhf` || ARM, hard float ||
|| `armeb` || ARM, big endian ||
|| `powerpc` || PowerPC ||
|| ... || ||

Substitute `[release]` by the Debian- oder Ubuntu-relase you want to set up, e.g.
`quantal`, `precise`, or `oneiric` for Ubuntu; `squeeze` or `lenny` for Debian.

To view the environments you generated, execute

    schroot --list --all

To change into the environment, use

    schroot -c [name]
for example

    schroot -c precise-armel-source

In this environment, you can [compile](/wiki:source/) IBR-DTN easily. *Beware*: This will take long!
