# Routing Handshake Protocol

Bundles with routing requests or responses are directed to dtn://eid-of-the-node/routing.

### message types
  * HANDSHAKE_INVALID (0)
  * HANDSHAKE_REQUEST (1)
  * HANDSHAKE_RESPONSE (2)

### request / response types
  * BLOOM_FILTER_SUMMARY_VECTOR (1)
  * BLOOM_FILTER_PURGE_VECTOR (2)
  * DELIVERY_PREDICTABILITY_MAP (3)
  *  PROPHET_ACKNOWLEDGEMENT_SET (4)


### Request Message Format (HANDSHAKE_REQUEST)


    +--------------------------+--------------------------+
    |  message type (*)        |  number of items (*)     |
    +--------------------------+--------------------------+
    |  request type (*)                                   |
    +-----------------------------------------------------+
    |  request type (*)                                   |
    +-----------------------------------------------------+
    |  request type (*)                                   |
    +-----------------------------------------------------+
    |  ...                                                |
    +-----------------------------------------------------+
    
    (*) SDNV encoded positive number


### Response Message Format (HANDSHAKE_RESPONSE)


    +--------------------------+--------------------------+
    |  message type (*)        |  lifetime (*)            |
    +--------------------------+--------------------------+
    | number of response items (*)                        |
    +--------------------------+--------------------------+
    | response type (*)        | response data length (*) |
    +--------------------------+--------------------------+
    | response data                                       |
    +-----------------------------------------------------+
    | response type (*)        | response data length (*) |
    +--------------------------+--------------------------+
    | response data                                       |
    +-----------------------------------------------------+
    | response type (*)        | response data length (*) |
    +--------------------------+--------------------------+
    | response data                                       |
    +-----------------------------------------------------+
    |  ...                                                |
    +-----------------------------------------------------+
    
    (*) SDNV encoded positive number

### Sequence Diagram

![Sequence Diagram](https://raw.githubusercontent.com/ibrdtn/ibrdtn/master/docs/handshake-protocol.png "Logo Title Text 1")
