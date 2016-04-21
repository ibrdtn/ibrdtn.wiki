# Install from source

The IBR-DTN Daemon and Tools are depending on the libraries ibrdtn and ibrcommon (both provided on this page). The common way would be to compile all packages with the combination of "./configure", "make" and "make install". If you respect the right order, which is ibrcommon, ibrdtn and then ibrdtnd or ibrdtn-tools, the build process should work fine.

  * [ibrcommon-1.0.1.tar.gz](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases/ibrcommon-1.0.1.tar.gz)
  * [ibrdtn-1.0.1.tar.gz](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases/ibrdtn-1.0.1.tar.gz)
  * [ibrdtnd-1.0.1.tar.gz](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases/ibrdtnd-1.0.1.tar.gz)
  * [ibrdtn-tools-1.0.1.tar.gz](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases/ibrdtn-tools-1.0.1.tar.gz)

If you like to install the binaries to a special path, we recommend the following [script](https://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases/ibrdtn-1.0.0.sh).


    #!/bin/bash
    #
    
    VERSION=1.0.1
    REPOSITORY=http://www.ibr.cs.tu-bs.de/projects/ibr-dtn/releases
    MODULES="ibrcommon ibrdtn ibrdtnd ibrdtn-tools"
    
    # build ibrcommon with openssl support
    CONFOPTS="--with-openssl "
    
    # build with support for HTTP convergence layer (need curl library)
    CONFOPTS+="--with-curl "
    
    # build with support for IEEE 802.15.4 LoWPAN
    CONFOPTS+="--with-lowpan "
    
    # build with support for sqlite bundle storage
    CONFOPTS+="--with-sqlite "
    
    # build with support for bundle security protocol
    CONFOPTS+="--with-dtnsec "
    
    # build with bundle compression support
    CONFOPTS+="--with-compression "
    
    # build with tcpcl tls support
    CONFOPTS+="--with-tls "
    
    # build with dtndht support
    #CONFOPTS+="--with-dht "
    
    # build with libtffs support
    #CONFOPTS+="--with-tffs=/usr "
    
    # download, extract and compile all archives
    for MOD in ${MODULES}; do
            if [ ! -e "${MOD}-${VERSION}.tar.gz" ]; then
                    wget ${REPOSITORY}/${MOD}-${VERSION}.tar.gz
            fi
    
            if [ ! -d "${MOD}-${VERSION}" ]; then
                    tar xvzf ${MOD}-${VERSION}.tar.gz
            fi
    
            cd ${MOD}-${VERSION}
            ./configure ${CONFOPTS} $@
    
            if [ $? -gt 0 ]; then
                    echo "error while configure ${MOD}"
                    exit 1
            fi
    
            make
    
            if [ $? -gt 0 ]; then
                    echo "error while compiling ${MOD}"
                    exit 1
            fi
    
            cd ..
    
    	if [ "${MOD}" == "ibrcommon" ]; then
    		CONFOPTS+="--with-ibrcommon=$(pwd)/ibrcommon-${VERSION} "
    	fi
    
    	if [ "${MOD}" == "ibrdtn" ]; then
    		CONFOPTS+="--with-ibrdtn=$(pwd)/ibrdtn-${VERSION} "
    	fi
    done

The line with "export ..." belongs to the important part of this script. Only with them it is possible to compile the packages without installing the libraries step by step.

Copy the script to your working directory and call it like this. The script is named "ibrdtn-0.12.1.sh" in this case and the "--prefix=" parameter is optional.


    bash ibrdtn-0.12.1.sh --prefix=/place/to/install

## GIT repository

Have a look at the README-file in `ibrdtn/`, it gives you a list of packages to install.

If you like to work with the bleeding edge of the source code then you can checkout the GIT repository. A public summary of the repository is available on [github.com/ibrdtn](https://github.com/ibrdtn/ibrdtn). A short clone + configuration + compilation + installation goes like this:


    git clone https://github.com/ibrdtn/ibrdtn.git ibrdtn-repo
    cd ibrdtn-repo/ibrdtn
    bash autogen.sh
    ./configure
    make
    sudo make install

## Build Debian packages

Install all required packages using apt-get.


    sudo apt-get install devscripts build-essential cdbs pkg-config debhelper autotools-dev libnl-3-dev \
     libnl-genl-3-dev libnl-route-3-dev libnl-nf-3-dev libnl-cli-3-dev libssl-dev libssl-dev zlib1g-dev \
     libsqlite3-dev libcurl4-openssl-dev libdaemon-dev libvmime-dev libarchive-dev

Download all archives (ibrcommon, ibrdtn, ibrdtnd, ibrdtn-tools) to a build folder and extract them. Then change into each source folder and build the package using this command.


    debuild -i -us -uc -b
