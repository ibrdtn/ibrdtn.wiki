# In development: Email Convergence Layer


    #!html
    <div style="color:darkred;font-weight:bold;">This experimental new feature can currently only be found in a <a class="ext-link" style="color:darkred;" href="http://git.ibr.cs.tu-bs.de/?p=ibrdtn.git;a=shortlog;h=refs/heads/gernert/mailcl"><span class="icon">development branch</span></a> of IBR-DTN!</div>

The Email Convergence Layer (MCL) adds the ability to transmit bundles to other nodes via SMTP/IMAP. This is helpful if two nodes are unable to establish a direct connection via the TCP/UDP convergence layer but are able to communicate with a mail server or if the two nodes are not online at the same time and no third node is available to take care of the transmission. In the following chapter we will show you how you can enable the Email Convergence Layer, what requirements need to be fulfilled and what configurations are available.

A description of the underlying protocol can be found in the following IETF draft:

[http://tools.ietf.org/html/draft-gernert-dtnrg-mailcl-01]


## Requirements

The implementation of the Email Convergence Layer is based on the [VMime  MIME and mail library for C++](http://www.vmime.org/), created by [Kisli](http://www.kisli.com/) and [Vincent Richard](http://www.vincent-richard.net). VMime is available for UNIX and Windows based systems. In the following we presume that you are working with a UNIX based system. When  building IBR-DTN from source, the first thing you need to do is install VMime. Please refer to the instructions given on [VMime's website](http://www.vmime.org/faq.html#faq-compile) for the installation. You will need at least VMime 0.9.1. Once you are done, you are ready to compile IBR-DTN with the Email Convergence Layer by running the following commands (make sure you have installed libibrcommon):


    mkdir ibrdtn
    cd ibrdtn
    git clone git://git.ibr.cs.tu-bs.de/ibrdtn.git ./
    git checkout gernert/mailcl
    cd ibrdtn
    ./autogen.sh
    ./configure
    make
    sudo make install

The "configure-script" will look for the VMime library and if it is found IBR-DTN will be ready to be compiled with the Email Convergence Layer:


    checking for VMIME... yes
    checking vmime/utility/smartPtrInt.hpp usability... yes
    checking vmime/utility/smartPtrInt.hpp presence... yes
    checking for vmime/utility/smartPtrInt.hpp... yes

## Setting up a node with MCL

First you need to create an email address for every single node that is going to use the Email Convergence Layer. One of our goals during MCL's implementation was being fully compatible with publicly available free email providers. Before you use such a provider make sure that the general business terms allow non-human controlled connections to their email services. Once you are done make sure you got all the connection related information for your mail server, such as the server address and port.

For safety and security we strongly recommend using an encrypted connection. With the MCL you are able to use TLS or SSL encrypted connections. You need the provider's SSL-certificate to establish a connection. If the provider does not offer a direct download you may try the following command to obtain the certificate (replace _SERVER_ and _PORT_):


    echo -n | openssl s_client -connect SERVER:PORT | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > ./SERVER.cert

Now you are done setting up the configuration file. An exemplary configuration is available in the folder _./daemon/etc/_. First you need to add the Email Convergence Layer to the already available convergence layers by adding it to the _net_interfaces_ option and by creating a new net configuration:


    #
    # a list (seperated by spaces) of names for convergence layer instances.
    #
    net_interfaces = lan0
    
    #
    # configuration for a convergence layer named lan0
    #
    net_lan0_type = email

Now IBR-DTN is able to use the Email Convergence Layer. The MCL itself is configured by the following options:


    #####################################
    # Email Convergence Layer settings  #
    #####################################
    
    #
    # The email address of the local node 
    #
    #email_address = root@localhost
    
    #
    # The address of the SMTP server. You may provide the hostname or an
    # IPv4/IPv6 address
    #
    #email_smtp_server = localhost
    
    #
    # The port of the SMTP server
    #
    #email_smtp_port = 25
    
    #
    # If authentication is needed to submit mails via the given SMTP server you
    # need to set this option to 'yes'
    #
    #email_smtp_need_authentication = no
    
    #
    # The username for the SMTP server
    #
    #email_smtp_username = root
    
    #
    # The password for the SMTP server
    #
    #email_smtp_password =
    
    #
    # The submit interval in seconds. If you set this to 0 or below, bundles will
    # be submitted immediately
    #
    #email_smtp_submit_interval = 60
    
    #
    # If specified the email convergence layer will wait the specified seconds
    # for an answer from the SMTP server. If the server does not answer the
    # connection will be closed
    #
    #email_smtp_connection_timeout =
    
    #
    # After transmission of a bundle the connection will be kept open to allow
    # a fast transmission of following bundles. The time is specified in seconds 
    #
    #email_smtp_keep_alive = 30
    
    #
    # Specifies the used socket type for the SMTP connection. You can set this
    # to 'tls' to use a TLS encrypted connection or to 'ssl' to use an SSL one.
    # If nothing is specified a plain connection will be used
    #
    #email_smtp_socket_type =
    
    #
    # The address of the IMAP server. You may provide the hostname or an
    # IPv4/IPv6 address
    #
    #email_imap_server = localhost
    
    #
    # The port of the IMAP server
    #
    #email_imap_port = 143
    
    #
    # The username for the IMAP server. If nothing is specified the SMTP username
    # will be reused
    #
    #email_imap_username =
    
    #
    # The password for the IMAP server. If nothing is specified the SMTP password
    # will be reused
    #
    #email_imap_password =
    
    #
    # Sets the IMAP folder in which the email convergence layer will look for
    # new mails. The folders will be separated by a forward slash '/'
    # (e.g. 'email_imap_folder = INBOX/folder 1/New Bundles')
    #
    #email_imap_folder =
    
    #
    # The lookup interval for new emails in seconds. If set to 0 or below,
    # the lookup will be disabled
    #
    #email_imap_lookup_interval =
    
    #
    # If specified the email convergence layer will wait the specified seconds
    # for an answer from the IMAP server. If the server does not answer the
    # connection will be closed
    #
    #email_imap_connection_timeout =
    
    #
    # Specifies the used socket type for the IMAP connection. You can set this
    # to 'tls' to use a TLS encrypted connection or to 'ssl' to use a SSL one.
    # If nothing is specified a plain connection will be used
    #
    #email_imap_socket_type =
    
    #
    # If set to 'yes' parsed emails will be deleted instead of being marked as read
    #
    #email_imap_purge_mail = no
    
    #
    # If you use a secured connection (tls/ssl) you need to provide the root CAs
    # here. Use a comma separated list to provide more than one certificate
    # (e.g. 'email_certs_ca = /certs/first.ca.pem,/certs/second.cs.pem'). The
    # certificate itself may be DER or PEM encoded
    #
    #email_certs_ca =
    
    #
    # If you use a secured connection (tls/ssl) you may provide a list of explicit
    # trusted certificates. Use a comma separated list to provide more than one
    # certificate (e.g. 'email_certs_ca = /certs/first.pem,/certs/second.pem'). The
    # certificate itself may be DER or PEM encoded
    #
    #email_certs_user =
    
    #
    # If a node with email convergence layer is discovered by DHT or IPND you
    # can specify here for how long this node is still available through the
    # email convergence layer after disappearing. The time is given in
    # seconds
    #
    #email_node_available_time = 1800
    
    #
    # If the node's mail server is unable to deliver a mail, an error message in
    # form of an email will be created. You can specify here after how many checks
    # for new mails a bundle will be marked as delivered. If a returning mail
    # matches a not delivered bundle the delivery will be re-attempted
    #
    #email_returning_mails_checks = 3

You need to comment in (remove the #) the required configuration options. After you are finished you are able to start IBR-DTN with the following command:



    dtnd -c /path/to/configuration/file.conf

If everything is configured and compiled correctly, you will see that the Email Convergence Layer is added to IBR-DTN:


    INFO: EMail ConvergenceLayer added

## Pitfalls

 * Make sure that no spam detection software is blocking incoming emails
 * Check the maximum allowed file size for emails by your provider. If a bundle payload is bigger than the allowed email size the MCL is unable to submit the mail
 * Make sure you are deleting old mails from your INBOX (option _email_imap_purge_mail_ set to _yes_)