# List of Tools

Here is a list of the tools included in the IBR-DTN suite, with a brief function description and a usage example.

|| *command* || *function description* || *usage example* ||
|| `dtnconvert` || creates bundles in standard output || `cat content | dtnconvert -c -s dtn://host1/echo` ||
|| `dtnd` || the IBR-DTN daemon || `dtnd -i eth0` ||
|| `dtninbox` || defines a folder, where incoming bundles are stored || _[tar error]_ ||
|| `dtnoutbox` || periodically sends files from an outbox folder || `dtnoutbox outboxSender1 outboxFolder/ dtn://host1/echo` ||
|| `dtnping` || ping another dtn instance || `dtnping dtn://host2/echo` ||
|| `dtnrecv` || receive bundles || `dtnrecv --name dtnReceiver` ||
|| ~~`dtnrecv-ng`~~ || ~~next generation of dtnrecv~~ || _deprecated_ ||
|| `dtnsend` || send bundles || `dtnsend dtn://host2/dtnReceiver` ||
|| `dtnstream` || sets up a stream  ||_ see [wiki:ibr-dtn-tut#dtnstream]_ ||
|| `dtntracepath`   || dtn-version of tracepath || `dtntracepath dtn://host1/echo` ||
|| `dtntrigger` || triggers a script upon received bundles || `dtntrigger triggerReceiver bash ./triggerScript` ||
|| `dtntunnel` || creates a dtn-tunnel, through which IP packets can be routed || `dtntunnel dtn://host1/tunnel`, _needs root! _ ||

*Tip*: You can use each command together with the `-h` option, it will give you the syntax and parameters.
