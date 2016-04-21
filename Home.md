# Welcome to the IBR-DTN Project
[[TOC]]
This implementation of the bundle protocol [RFC5050](http://tools.ietf.org/html/rfc5050) is designed for embedded systems like the [RouterBoard 532A](http://www.routerboard.com/rb500.html) or [Ubiquiti RouterStation Pro](http://ubnt.com/rspro) and can be used as framework for DTN applications.

The module-based architecture with miscellaneous interfaces, makes it possible to change functionalities like routing or storage of bundle just by inheriting a specific class.

## Software

  * [ChangeLog](/wiki:changelog/)
  * [Download](/wiki:download/)
  * [License](/wiki:license/)
  * [Android Development](/wiki:android-dev/)
  * [Documentation](/wiki:docs/)
  * [Bug report instructions](/wiki:docs/bug-report/)
  * [Google+ Profile](https://plus.google.com/116901900295827463926)
  * [FAQ](/wiki:FAQ/)

## Runs on ...

  * [Debian](http://www.debian.org/)
  * [Ubuntu](http://www.ubuntu.com/)
  * [MacOS X](http://www.apple.com/de/osx/)
  * [Raspberry Pi](http://www.raspberrypi.org/)
  * [BeagleBone](http://beagleboard.org/bone)
  * [Android](http://www.android.com/)

## Features

  * Bundle Protocol ([RFC5050](http://tools.ietf.org/html/rfc5050))
  * Bundle Security Protocol ([RFC6257](http://tools.ietf.org/html/rfc6257))
  * Socket based API
  * AgeBlock support and bundle age tracking ([draft-irtf-dtnrg-bundle-age-block-01](http://tools.ietf.org/html/draft-irtf-dtnrg-bundle-age-block-01))
  * [Scope Control Hop Limit Block](http://tools.ietf.org/html/draft-fall-dtnrg-schl-00) support
  * Experimental support for compressed bundle payload
  * [Bundle-in-Bundle](http://tools.ietf.org/html/draft-irtf-dtnrg-bundle-encapsulation-06) support
  * IPv6 support
  * [Applications](/wiki:toollist/): dtnsend, dtnrecv, dtntrigger, dtnping, dtntracepath, dtninbox, dtnoutbox, dtnstream

  * Convergence Layer
    * TCP/IP convergence layer [http://tools.ietf.org/html/draft-irtf-dtnrg-tcp-clayer-02 draft-irtf-dtnrg-tcp-clayer-02]
    * TLS extension for TCP convergence layer by Stephen Röttger
    * UDP/IP convergence layer [http://tools.ietf.org/html/draft-irtf-dtnrg-udp-clayer-00 draft-irtf-dtnrg-udp-clayer-00]
    * IP neighbor discovery based on [http://tools.ietf.org/html/draft-irtf-dtnrg-ipnd-01 draft-irtf-dtnrg-ipnd-01]
    * HTTP convergence layer by Robert Heitz ([http://www.ibr.cs.tu-bs.de/projects/ibr-dtn/DT-HTTP.tar Java Servlet])
    * IEEE 802.15.4 LoWPAN convergence layer by Stefan Schmidt
    * Generic datagram convergence layer with IEEE 802.15.4 and UDP support
  * Routing Modules
    * Routing with static connections
    * Forward bundles on discovery
    * Epidemic routing with bloomfilter
    * Flooding routing scheme
    * PRoPHET Routing
  * Storage Modules
    * Memory-based storage
    * Persistent storage in file-system
    * [http://www.sqlite.org/ SQLite Storage]

## Public Node

For participation in the [DTN-Bone](http://www.dtnrg.org/wiki/DtnBone) we setup a special node running our DTN software.

  * Geographic Location: Brunswiek, Germany, OH: [52.27321, 10.52521](http://maps.google.com/?q=52.27321,10.52521)
  * Node DNS name or IP address: dtnbucket.ibr.cs.tu-bs.de (134.169.35.178)
    * Buffalo [http://buffalo.nas-central.org/wiki/HardwarePro Terastation Pro]
    * Implementation: IBR-DTN 0.12
    * EID: dtn://dtnbucket.ibr.cs.tu-bs.de
    * CL: TCP, UDP
    * Ports: 4556/tcp, 4556/udp
  * Applications
    * DTN camera 1: dtn://dtnbucket.ibr.cs.tu-bs.de/webcam01
    * DTN camera 2: dtn://dtnbucket.ibr.cs.tu-bs.de/webcam02
    * Send a picture to the cameras and you get a reply with a picture.

## Starting Points

  * [Download](/wiki:download/)
  * [Documentation](/wiki:docs/)
  * [Mailing list](https://mail.ibr.cs.tu-bs.de/mailman/listinfo/ibr-dtn)
  * [IBR-DTN on Google+](https://plus.google.com/116901900295827463926)
  * [Delay Tolerant Networking Research Group](http://www.dtnrg.org/wiki)


For a complete list of all wiki pages, see TitleIndex.