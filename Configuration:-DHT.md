# DHT Name Service

The DHT Name service allows resolution of EIDs to convergence layer addresses (TCPCL, UDPCL) for nodes connected to the internet, when local discovery mechanisms can not be used. This allows configurationless (no static routes needed) deployment and connectivity for DTN nodes in the internet. The DHT module uses the BitTorrent DHT, so availability of the DHT infrastructure should be very good most of the time.

A description of the concept can be found in the BT-DHT paper from CHANTS 2012:

[Schildt, S., Lorentzen, T., Morgenroth, J., Pöttner, W.-B., & Wolf, L. (2012). Free-riding the BitTorrent DHT to improve DTN connectivity. Proceedings of the seventh ACM international workshop on Challenged networks - CHANTS  ’12 (p. 9). New York, New York, USA: ACM Press. doi:10.1145/2348616.2348619](http://www.ibr.cs.tu-bs.de/bib/acmdl/?http://dl.acm.org/authorize?6729884)




## Requirements
The BT-DHT module in IBR-DTN is based on the DHT implementation found in the [Transmission BitTorrent client](http://www.transmissionbt.com). The DHT code is also available separately at the authors page

http://www.pps.univ-paris-diderot.fr/~jch/software/bittorrent/


DTN DHT should be supported on all platforms. It is not included in the Andorid builds, as it does not make sense for energy constrained mobile devices.

== Configuration == 

This are the DHT configuration options that can be used in the main ibrdtn configuration file


    #####################################
    # DHTNameService settings           #
    #####################################
    
    #
    # Enable the DHT, if it was compiled
    # Default is no
    #
    dht_enabled = yes
    
    #
    # Set the udp port, the DHT should working on
    # Default is 9999
    # If Port is 0, a random Port will be chosen for each run
    #
    #dht_port = 9999
    
    #
    # Here you can choose a static DHT ID, which is very common
    # Default is none -> a random ID per run will be generated
    #dht_id = <randomstring>
    
    #
    # Enables DHT on IPv4 socket
    # Default is yes
    #
    #dht_enable_ipv4 = yes
    
    #
    # Enables DHT on IPv6 socket
    # Default is yes
    #
    #dht_enable_ipv6 = yes
    
    #
    # Bind the DHT to a specific IPv4 Address
    # Default is the any device
    #
    #dht_bind_ipv4 = 127.0.0.1
    
    #
    # Bind the DHT to a specific IPv6 Address
    # Default is the any device
    #
    #dht_bind_ipv6 = ::1
    
    #
    # Specify the file, where the DHT can save all good nodes
    # for faster restart on next session
    # Default is no file, but it should be set
    # 
    #dht_nodes_file = <filepath>
    
    #
    # Enable DNS Bootstrapping for the DHT
    #
    #dht_bootstrapping = yes
    
    #
    # DNS Bootstrapping by giving domain names of wellknown nodes
    #dht_bootstrapping_domains = [domain] [...]
    #
    # Example:
    #dht_bootstrapping_domains = dtndht.ibr.cs.tu-bs.de
    #
    # Default is an empty string
    #dht_bootstrapping_domains =
    
    #
    # IP Bootstrapping from wellknown IP (and port) addresses of nodes
    #dht_bootstrapping_ips = [ip [port]]; [ip [port]]; ...
    #
    # Example:
    #dht_bootstrapping_ips = 192.168.0.1; 192.168.0.2 8888;
    #
    # Default is an empty string
    #dht_bootstrapping_ips =
    
    #
    # Blacklist support of the DHT can be switch on and off
    #
    # Default is yes
    #dht_blacklist = yes
    
    #
    # Announcing myself on the DHT
    #
    # Default is yes
    #dht_self_announce = yes
    
    #
    # Minimum necessary rating of a DHT information
    #
    # The lowest rating is 0: the node information has been sent by only one DHT node
    # The maximum rating is 10 (for single lookups) and means: 10 or more different DHT nodes sent the information
    #
    # If the rating of an incoming information is lower, it will be ignored
    #
    # Default is 1
    #dht_min_rating = 1
    
    #
    # Allow announcing neighbours
    #
    # Default is yes
    #dht_allow_neighbour_announcement = yes
    
    #
    # Allow all neighbours announce them to be neighbour to me
    # For privacy reasons, you could turn this off
    #
    # Default is yes
    #dht_allow_neighbours_to_announce_me = yes
    
    #
    # Ignoring the neighbour information sent by a node, found on the DHT
    #
    # Default is no
    #dht_ignore_neighbour_informations = no

### Notable options
#### dht_id

The position in a DHT is determined by its node id. If you set the node id, it means a node can faster reestablish a connection to the DHT if it is restarted, because its old neighborhood is still valid. For maximum efficiency use together with the dht_nodes_file option. Even without that option setting dht_id can help if there are only a couple of minutes between shutting down and restarting your node: Nodes from your old neighborhood will contact you, and if your dht_id didn't change these are still the "right" nodes.

#### Control of neighbor announcements
Local neighbors can be announced in the DHT. There are 3 options to influence handling of neighbors. If dht_allow_neighbour_announcement  is set, a node will publish a list of its direct neighbors (detected e.g. via IPND) to the DHT. This can be useful for mobile phoens, who are unsuitable to join the DHT themselves, but who can be announced as neighbors by a neighboring DTN Router. If a node does not want to be announced in the DHT by another node it can set the dht_allow_neighbours_to_announce_me to no. This will add a new field to the IPND beacon, that will prevent compliant BT-DHT implementations form adding that neighbor to the neighbor list in the DHT. The last option handles how found neighbors are dealed with. If dht_ignore_neighbour_informations is set to yes, the BT-DHT component will not announce neighbors to IBR-DTN. This can be useful, in case you are only interested in direct lookups, and want to reduce the load on a node.

## Pitfalls
 * In the DHT EIDs are case sensitive.
 * It may not work if you are behind a NAT