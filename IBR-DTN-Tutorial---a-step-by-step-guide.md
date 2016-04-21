# IBR-DTN Tutorial - a step by step guide
[[TOC]]
## Installation

First of all, you have to   [download and install](/wiki:download/) the IBR-DTN software. There are several possibilities to do that, depending on your device.

== The IBR-DTN daemon ==	
For this tutorial, you will need at least two devices with IBR-DTN installed. Let us assume, you set up IBR-DTN on following hosts:
		* Desktop PC (`host1`), connected via LAN
		* Laptop (`host2`), connected wie wireless LAN

You need to determine the name of the active interface, use the command `ip address` to do that. In this example, we get `eth0` for host1 and `wlan0` for host2; which also is the most common case. Do not use the loopback-interface `lo`!

Start the DTN deamon on both machines, use the interface names from the previous step:
		

    user@host1:~$ dtnd -i eth0
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: Using default settings. Call with --help for options.
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: IBR-DTN daemon 0.8.0 (build exported)
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: Local node name: dtn://host1
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: using bundle storage in memory-only mode
    Thu Mar  7 16:45:12 2013 INFO DiscoveryAgent: listen to [ff02::142]:4551
    Thu Mar  7 16:45:12 2013 INFO DiscoveryAgent: listen to [224.0.0.142]:4551
    Thu Mar  7 16:45:12 2013 INFO DiscoveryAgent: add interface eth0
    Thu Mar  7 16:45:12 2013 INFO StandByManager: IPNDAgent adopted
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: Using default routing extensions
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: Forwarding of bundles enabled.
    Thu Mar  7 16:45:12 2013 INFO StandByManager: TCPConvergenceLayer adopted
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: TCP ConvergenceLayer added on eth0:4556
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: API initialized using tcp socket: loopback:4550
    Thu Mar  7 16:45:12 2013 INFO DTNEngine: daemon ready


    user@host2:~$ dtnd -i wlan0
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: Using default settings. Call with --help for options.
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: IBR-DTN daemon 0.8.0 (build exported)
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: Local node name: dtn://host2
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: using bundle storage in memory-only mode
    Thu Mar  7 16:46:31 2013 INFO DiscoveryAgent: listen to [ff02::142]:4551
    Thu Mar  7 16:46:31 2013 INFO DiscoveryAgent: listen to [224.0.0.142]:4551
    Thu Mar  7 16:46:31 2013 INFO DiscoveryAgent: add interface wlan0
    Thu Mar  7 16:46:31 2013 INFO StandByManager: IPNDAgent adopted
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: Using default routing extensions
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: Forwarding of bundles enabled.
    Thu Mar  7 16:46:31 2013 INFO StandByManager: TCPConvergenceLayer adopted
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: TCP ConvergenceLayer added on wlan0:4556
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: API initialized using tcp socket: loopback:4550
    Thu Mar  7 16:46:31 2013 INFO DTNEngine: daemon ready

You will notice, the daemon assigned names to both nodes, depending on the computers name: `dtn://host1` and `dtn://host2`. This behaviour can be changed in the configuration file /etc/ibrdtn/ibrdtnd.conf, e.g. if you want to use other names.

## dtnping
In order to test the connection, open a second terminal on host1 an execute the following command:


    user@host1:~$ dtnping dtn://host2/echo

which should result in an output similar to this one:


    64 bytes from dtn://host2/echo: seq=1 ttl=30 time=46.73 ms
    64 bytes from dtn://host2/echo: seq=2 ttl=30 time=45.52 ms
    64 bytes from dtn://host2/echo: seq=3 ttl=30 time=48.53 ms
    64 bytes from dtn://host2/echo: seq=4 ttl=30 time=46.65 ms
    64 bytes from dtn://host2/echo: seq=5 ttl=30 time=46.68 ms

If not, check whether you did the previous steps correctly.

Swap host1 and host2 in the command above to test transmitting bundles in the reverse direction.
		
When you think you are done, abort the dtnping by pressing `Ctrl + c`

## dtnsend & dtnrecv
	
Using IBR-DTN just for a simple ping is quite boring, so let's try the commands `dtnsend` and `dtnrecv`.
These commands are used for transferring files between DTN nodes. First, create a file with some content on host 1, e.g.


    user@host1:~$ echo IBR-DTN is great! > sendFile
	
Then register a receiver at host2:	


    user@host2:~$ dtnrecv --name dtnReceiver

Then, send the file from host2 to host1 to our receiver:

    user@host1:~$ dtnsend dtn://host2/dtnReceiver sendFile

The `dtnrecv` command should quit, printing the content of the file.

## dtnstream

A nice tool to demonstrate the powers of IBR-DTN is `dtnstream`. It allows to receive e.g. an internet radio stream on one dtn node and receive it with another node.

First, find the stream-url of your favorite radio station, we will use http://stream.laut.fm:80/jazzloft. In this tutorial, `host1` will receive the stream from the radio station and stream it through dtn to `host2`.

Set up the receiver, pipe the incoming stream into a suitable player like `mp123` or vlc.

    user@host2:~$ dtnstream -s streamReceiver | mpg123 -

On the sending node, we use `wget` to get the stream and pipe it into `dtnstream`

    user@host1:~& wget -O - http://stream.laut.fm:80/jazzloft | dtnstream  -d dtn://host2/streamReceiver -s streamSource

You should now receive the stream on `host2` via DTN.

## dtninbox & dtnoutbox

The tools `dtninbox` and `dtnoutbox` can automatize the process of sending an receiving bundles. If a new file is created in the outbox, it will be delivered into the inbox automatically. Set up the receiving side as follows:


    user@host1:~$ mkdir inboxFolder 
    user@host1:~$ dtninbox inboxReceiver inboxFolder/

And the sending side:

    user@host2:~$ mkdir outboxFolder
    user@host2:~$ dtnoutbox outboxSender outboxFolder/ dtn://host1/inboxReceiver

Now, open another terminal on `host2` and `cd` into the `outboxFolder`, create a few files:


    user@host2:~/outboxFolder$ echo content > file1
    user@host2:~/outboxFolder$ echo foobar > file2
    user@host2:~/outboxFolder$ echo asdfg > file3

All files will be transmitted shortly and appear in the `inboxFolder`.

## dtninbox & dtnsend
If you want to use `dtninbox` together with `dtnsend` instad of `dtnoutbox`, simply add a piped tar in front of the `dtnsend` command:

    user@host2:~$ tar c fileTransfer | dtnsend dtn://host1/inboxReceiver

## Shell Scripting

The tool dtntrigger allows to execute a script for each incoming bundle. An example usage is documented [here](/wiki:docs/dtntrigger/).

## terminate the daemon

Quit the dtnd by pressing `Ctrl + c.`