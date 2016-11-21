This implementation of the bundle protocol [RFC5050](http://tools.ietf.org/html/rfc5050) is designed for embedded systems like the [RouterBoard 532A](http://www.routerboard.com/rb500.html) or [Ubiquiti RouterStation Pro](http://ubnt.com/rspro) and can be used as framework for DTN applications.

The module-based architecture with miscellaneous interfaces, makes it possible to change functionalities like routing or storage of bundle just by inheriting a specific class.

## IBR-DTN

  * [[Install IBR-DTN|Install-IBR-DTN]]
  * [[IBR-DTN Tutorial: a step by step guide|IBR DTN Tutorial: a step by step guide]]
  * [[Linux Applications|Applications]]: dtnsend, dtnrecv, dtntrigger, dtnping, dtntracepath, dtninbox, dtnoutbox, dtnstream
  * [IBR-DTN on Google Play](https://play.google.com/store/apps/details?id=de.tubs.ibr.dtn) and [Client Apps for IBR-DTN on Google Play](https://play.google.com/store/apps/developer?id=IBR,+TU+Braunschweig)

## Help
  * [[Bug report instructions|Bug report instructions]]
  * [Google+](https://plus.google.com/116901900295827463926)
  * [Mailing list](https://mail.ibr.cs.tu-bs.de/mailman/listinfo/ibr-dtn)
  * [Publications](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/)
  * [Dissertation: Event-driven Software-Architecture for Delay- and Disruption-Tolerant Networking](http://www.digibib.tu-bs.de/?docid=00061364)
  * [Delay Tolerant Networking Research Group](http://www.dtnrg.org/)

## Technical Details and Configuration

  * Bundle Security Protocol
  * Convergence Layers
    * [[TCP/UDP|Configuration: TCP UDP]]
    * [[IEEE 802.15.4 (lowpan)|Configuration: IEEE 802.15.4]]
    * [[Datagram-based (UDP, IEEE 802.15.4)|Configuration: Datagram]]
    * [[Mail (SMTP/IMAP)|Configuration: Mail]]
  * [[DHT Name Service|Configuration: DHT]]
  * Discovery
  * Fragmentation
  * Routing
    * [[Routing Handshake Protocol|Configuration: Routing Handshake Protocol]]
    * Modules
  * Scheduling
  * Storage
  * Time Synchronization
  * [[dtntrigger documentation|dtntrigger]]

## Development of Clients/Apps

  * [[Android Apps|Android Development]]
  * [[Desktop Clients API|API]]
  * [Simple Java API by Maël Auzias](https://github.com/auzias/ibrdtn-api)

## Development of IBR-DTN daemon

  * [[Build IBR-DTN|Build IBR-DTN]]
  * [[Build IBR-DTN for Android|Build IBR-DTN for Android]]
  * [[Cross-Compile IBR-DTN for embedded systems|HOWTO: Cross Compile IBR DTN]]
  * [Doxygen documentation](http://www.ibr.cs.tu-bs.de/projects/ibr-dtn/doxygen/0.12.1)
  * [[Developer Guidelines|Developer Guidelines]]
  * [[FAQ|FAQ]]
  * [[License|License]]
  * [[ChangeLog|ChangeLog]]
  * [[HOWTO: Auto-IP address configuration on OpenWRT|HOWTO: Auto-IP address configuration on OpenWRT]]
  * [[HOWTO: Visualize the DTN network|HOWTO: Visualize the DTN network]]

## Features

  * Runs on Debian, Ubuntu, Android, MacOS X, Raspberry Pi, BeagleBone
  * Bundle Protocol ([RFC5050](http://tools.ietf.org/html/rfc5050))
  * Bundle Security Protocol ([RFC6257](http://tools.ietf.org/html/rfc6257))
  * Socket based API
  * AgeBlock support and bundle age tracking ([draft-irtf-dtnrg-bundle-age-block-01](http://tools.ietf.org/html/draft-irtf-dtnrg-bundle-age-block-01))
  * [Scope Control Hop Limit Block](http://tools.ietf.org/html/draft-fall-dtnrg-schl-00) support
  * Experimental support for compressed bundle payload
  * [Bundle-in-Bundle](http://tools.ietf.org/html/draft-irtf-dtnrg-bundle-encapsulation-06) support
  * IPv6 support
  * [[Applications|Applications]]: dtnsend, dtnrecv, dtntrigger, dtnping, dtntracepath, dtninbox, dtnoutbox, dtnstream
  * Convergence Layer
    * TCP/IP convergence layer ([draft-irtf-dtnrg-tcp-clayer-02](http://tools.ietf.org/html/draft-irtf-dtnrg-tcp-clayer-02))
    * TLS extension for TCP convergence layer by Stephen Röttger
    * UDP/IP convergence layer ([draft-irtf-dtnrg-udp-clayer-00](http://tools.ietf.org/html/draft-irtf-dtnrg-udp-clayer-00))
    * IP neighbor discovery based on ([draft-irtf-dtnrg-ipnd-01](http://tools.ietf.org/html/draft-irtf-dtnrg-ipnd-01))
    * HTTP convergence layer by Robert Heitz ([Java Servlet](http://www.ibr.cs.tu-bs.de/projects/ibr-dtn/DT-HTTP.tar))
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
    * [SQLite Storage](http://www.sqlite.org/)

## Public Node

For participation in the [DTN-Bone](http://www.dtnrg.org/wiki/DtnBone) we setup a special node running our DTN software.

  * Geographic Location: Braunschweig, Germany, OH: [52.27321, 10.52521](http://maps.google.com/?q=52.27321,10.52521)
  * Node DNS name or IP address: dtnbucket.ibr.cs.tu-bs.de (134.169.35.178)
    * Buffalo [Terastation Pro](http://buffalo.nas-central.org/wiki/HardwarePro)
    * Implementation: IBR-DTN 0.12
    * EID: dtn://dtnbucket.ibr.cs.tu-bs.de
    * CL: TCP, UDP
    * Ports: 4556/tcp, 4556/udp
  * Applications
    * DTN camera 1: dtn://dtnbucket.ibr.cs.tu-bs.de/webcam01
    * DTN camera 2: dtn://dtnbucket.ibr.cs.tu-bs.de/webcam02
    * Send a picture to the cameras and you get a reply with a picture.