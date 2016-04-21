# TCP / UDP

Using the standard convergence layers for TCP or UDP is quite simple. First, you need a working IP stack. Then you can configure the daemon to bind on specific networking interfaces. The default port for TCP and UDP is 4556.

== Example configuration == 

In this example the daemon is configured to use two interfaces. A UDP convergence layer is bound on *eth0* with port 4556 and a TCP convergence layer is bound to *eth1* with port 4556. It is necessary to specify a name for the configuration group. In this case it is lan0 for the UDP part and lan1 for the TCP part. Finally, the configuration have to be activated by setting them as *net_interfaces*.


    # define a UDP channel on eth0 with port 4565
    net_lan0_type = udp
    net_lan0_interface = eth0
    net_lan0_port = 4556
    
    # define a TCP channel on eth1 with port 4565
    net_lan1_type = tcp
    net_lan1_interface = eth1
    net_lan1_port = 4556
    
    # add two convergence layers
    net_interfaces = lan0 lan1