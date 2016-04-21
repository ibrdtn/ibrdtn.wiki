# Datagram convergence layer

The generic datagram convergence layer is a protocol abstraction layer. It implements sequence numbers, flow-control (stop and wait), error correction and neighbor discovery for all non-reliable datagram oriented communication channels.

== Example configuration == 


    # define a UDP channel on eth0 with port 4565
    net_lan0_type = dgram:udp
    net_lan0_interface = eth0
    net_lan0_port = 4565
    
    # define a IEEE 802.15.4 channel on wpan0 with panid 1920
    net_lowpan0_type = dgram:lowpan
    net_lowpan0_interface = wpan0
    net_lowpan0_port = 1920
    
    # add two convergence layers
    net_interfaces = lan0 lowpan0

## Automatic Interface Set-up

To set-up the IEEE 802.15.4 radio interface automatically in Debian you need to add the radio module 'at86rf230' to /etc/modules.conf and these lines to the /etc/network/interfaces file:


    auto wpan0
    iface wpan0 inet manual
            pre-up if [ -z "$(iz list | grep wpan0)" ]; then iz add `iz listphy | head -n 1 | awk -F ' ' ' { print $1 } '`; fi
            post-up iz set wpan0 0x780 0x01 24

Change the values as necessary:

 * 0x780 = PAN ID
 * 0x01 = Short address
 * 24 = Channel