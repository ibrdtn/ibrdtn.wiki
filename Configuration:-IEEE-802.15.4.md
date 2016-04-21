# IEEE 802.15.4 Convergence Layer

This convergence layer split up bundles into segments and send them over IEEE 802.15.4. However, it does not implement necessary mechanism to be reliable. Thus it is marked as deprecated. Use the [Datagram Convergence Layer](/wiki:docs/cl/datagram/) for lowpan instead.

## Requirements

Linux IEEE 802.15.4 stack and drivers.

== Example configuration == 


    # define a tcp convergence layer on eth0 with port 4556
    net_lan0_type = tcp
    net_lan0_interface = eth0
    net_lan0_port = 4556
    
    # define a lowpan convergence layer on wpan0 with panid 1920
    net_lowpan0_type = lowpan
    net_lowpan0_interface = wpan0
    net_lowpan0_port = 1920
    
    # add two convergence layers
    net_interfaces = lan0 lowpan0