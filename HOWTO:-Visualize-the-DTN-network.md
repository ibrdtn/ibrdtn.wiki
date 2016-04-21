# HOWTO: Visualize the DTN network

If your network is configured to use PRoPHET routing, it is possible to explore the topology by sending a dtntracepath to all known nodes. The following script gathers all paths in the network.


    #!/bin/bash
    #
    
    NODES=$(echo -e "protocol management\nrouting prophet info\n" | netcat localhost 4550 | tail -n+4 | awk '{print $1}')
    DATADIR="$(pwd)/data"
    DATAFILE="${DATADIR}/links.dat"
    CSVFILE="${DATADIR}/links.csv"
    
    mkdir -p ${DATADIR}
    
    # clear the data file
    echo -n "" > ${DATAFILE}
    
    for N in ${NODES}; do
        NODE=${N%?}
        echo "Exploring path to ${NODE}"
    
        if [ "${NODE:0:4}" = "dtn:" ]; then
            ECHO_NODE=${NODE}/echo
        elif [ "${NODE:0:4}" = "ipn:" ]; then
            ECHO_NODE=${NODE}.11
        else
            continue
        fi
    
        PREVHOP=""
        dtntracepath -p ${ECHO_NODE} | grep -e "^       # " | while read line
        do
            HOP=$(echo $line | awk -F '# ' '{print $2}')
    
            if [ "${PREVHOP}" = "${HOP}" ]; then
                continue
            fi
    
            if [ -n "${PREVHOP}" ]; then
                echo -e "\t${PREVHOP} \t=>\t ${HOP}"
                echo "${PREVHOP},${HOP}" >> ${DATAFILE}
            fi
    
            PREVHOP=${HOP}
        done
    done
    
    cat ${DATAFILE} | sort -u > ${CSVFILE}

The result can be easily used to graph the topology using Google's FusionTables.

https://www.google.com/fusiontables/data?dsrcid=implicit

Simply load the "links.csv" file into a FusionTable and add a chart view.