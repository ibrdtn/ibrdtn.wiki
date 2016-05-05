# Application Programming Interface

By default the API of the daemon is available via TCP on localhost, port 4550.

 * [API Documentation](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/apidoc/0.12/api.pdf)

## Test with telnet

The protocol is based on plain text. That makes it easy to test with tools like telnet or netcat.


    $ telnet localhost 4550
    Trying ::1...
    Connected to localhost.
    Escape character is '^]'.
    IBR-DTN 0.11.0 (build dfb7402) API 1.0
    protocol management
    200 SWITCHED TO MANAGEMENT
    neighbor list
    200 NEIGHBOR LIST
    dtn://cloud.dtnbone.dtn
    dtn://snowflake.dtn
    

## DTN Application API

The API for DTN Applications is described in the [API latex document](https://github.com/ibrdtn/ibrdtn/blob/master/ibrdtn/daemon/doc/api.tex) as part of the distribution package. For those who can not find it a [precompiled version](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/apidoc/0.12/api.pdf) is available.

## Management API

This API level is accessable via "protocol management".

### neighbor list

Shows all available neighbor


    neighbor list
    200 NEIGHBOR LIST
    dtn://cloud.dtnbone.dtn
    dtn://snowflake.dtn

### stats info

Displays statistics about the current daemon instance.


    stats info
    200 STATS INFO
    Uptime: 236
    Neighbors: 2
    Storage-size: 0

### stats bundles

Show bundle related statistics.


    stats bundles
    200 STATS BUNDLES
    Stored: 1
    Expired: 6
    Generated: 12
    Received: 7
    Transmitted: 7
    Aborted: 3
    Requeued: 24
    Queued: 19

### stats convergencelayers

Shows the traffic in bytes of each convergence layers.

*Hint:* To show traffic stats the option "stats_traffic = yes" is required in the configuration file.


    stats convergencelayers
    200 STATS CONVERGENCELAYERS
    TCP|in: 0
    TCP|out: 0
    DGRAM:UDP|in: 833
    DGRAM:UDP|out: 0

### Example: Python

This example queries the neighbor list of the local daemon.


    #!/usr/bin/python
    #
    #
    
    import socket
    import sys
    
    HOST='localhost'
    PORT=4550
    
    ''' create a socket '''
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    except socket.error, msg:
        sys.stderr.write("[ERROR] %s\n" % msg)
        sys.exit(1)
    
    ''' connect to the daemon '''
    try:
        sock.connect((HOST, PORT))
        fsock = sock.makefile()
    except socket.error, msg:
        sys.stderr.write("[ERROR] %s\n" % msg)
        sys.exit(1)
    
    ''' read header '''
    fsock.readline()
    
    ''' switch into management protocol mode '''
    sock.send("protocol management\n")
    
    ''' read protocol switch '''
    fsock.readline()
    
    ''' query neighbor list '''
    sock.send("neighbor list\n")
    
    data = fsock.readline()   
    while (len(data) > 1):    
        sys.stdout.write(data)
        data = fsock.readline()
    
    ''' close the socket '''
    sock.close()
    
    ''' finally exit the script '''
    sys.exit(0)