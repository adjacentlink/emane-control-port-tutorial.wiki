A statistic query is sent to retrieve one or more statistic values associated with a specified component. A component is specified using its corresponding build id. Names of one or more statistics may be specified. If no statistic names are specified, all of the component’s statistic values will be returned.

###<a name='Message Specification'></a> Message Specification
A statistic query request is a `Request` message with the `Request.type` set to `TYPE_REQUEST_QUERY` and the `Request.query.type` set to `TYPE_QUERY_STATISTIC`. The `Request.query.statistic.buildId` must be set to the build id of the target component. The `Request.query.statistic.names` list may contain zero or more statistic element names to query. Specifying no names will result in all statistic values being returned.

The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for a statistic query request. For illustrative purposes, only those relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
  message Query
  {
    // Query the emulator for component statistic values
    message Statistic
    {
      // build id of the target component
      required uint32 buildId = 1;
      
      // statistic element names to retrieve
      // specify none to retrieve all
      repeated string names = 2;
    }

    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_STATISTIC
    optional Statistic statistic = 3;
  }

  // Request message types
  enum RequestMessageType
  {
    TYPE_REQUEST_QUERY = 1;
  }

  // message sequence number referenced in corresponding
  // response message
  required uint32 sequence = 1;
  
  // set to the appropriate Request message type
  required RequestMessageType type = 2;

  // must be present when type == TYPE_REQUEST_QUERY
  optional Query query = 3;
}
```
A statistic query response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_QUERY` and the `Response.query.type` set to `TYPE_QUERY_STATISTIC`. The `Response.query.statistic.buildId` is set to the build id of the target component. The `Response.query.statistic.elements` list contains zero or more `Response.Query.Statistic.Element` instances. Each `Response.Query.Statistic.Element` contains a `name` and `value`. The `value` item is an `Any` instance ([[Working with Any Types]]).

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

Below is a condensed message definition for a statistic query response. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification. See [[Handling Errors]] for error response processing information.
```protobuf
message Response
{ 
  message Query
  {
    // Query response with component statistic
    // element values
    message Statistic
    {
      message Element
      {
        // statistic element name
        required string name = 1;

        // statistic element value
        required Any value = 2;
      }
      
      // build id of the target component
      required uint32 buildId = 1;

      // 0 or more statistic elements
      repeated Element elements = 2;
    }

    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_STATISTIC
    optional Statistic statistic = 4;
  }

  enum ResponseMessageType
  {
    TYPE_RESPONSE_QUERY = 1;
  }

  // message sequence number
  required uint32 sequence = 1;
  
  // reference sequence number corresponding to Request
  // message sequence number
  required uint32 reference = 2;
  
  // set to the appropriate Response message type
  required ResponseMessageType type = 3;

  // must be present when type == TYPE_RESPONSE_QUERY
  optional Query query = 4;
}
```

###<a name='Low-Level Example'></a> Low-Level Example
The below script sends a statistic query to the emulator instance running on *node-1*, targeting the largest build id of the largest NEM id present. Both the request and response messages are shown.

```Python
import socket
from helpers import transaction,getManifest
import emanesh.remotecontrolportapi_pb2 as remotecontrolportapi_pb2

# create a socket
sock = socket.socket()  

# connect to a running emulator instance
sock.connect(('node-1',47000))

# set the Request sequence number
sequence = 1

# retrieve the manifest from the running emulator instance
manifest = getManifest(sock,sequence)

# create a Request message
request = remotecontrolportapi_pb2.Request()

# set the Request sequence number
sequence += 1
request.sequence = sequence

# set the Request type
request.type = remotecontrolportapi_pb2.Request.TYPE_REQUEST_QUERY

# set the Request Query type
request.query.type = remotecontrolportapi_pb2.TYPE_QUERY_STATISTIC

# for this example, set the target build id to the smallest build id
# component contained in the smallest NEM id running in the emulator
request.query.statistic.buildId = max([x.buildId for x in manifest[max(manifest)]])

print '-' * 25,'\n','request\n','-' * 25
print request

response = transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
[statistic-query.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-query.py)

The above script produces the following output:
```
# ./statistic-query.py 
------------------------- 
request
-------------------------
sequence: 2
type: TYPE_REQUEST_QUERY
query {
  type: TYPE_QUERY_STATISTIC
  statistic {
    buildId: 3
  }
}

------------------------- 
response
-------------------------
sequence: 2
reference: 2
type: TYPE_RESPONSE_QUERY
query {
  type: TYPE_QUERY_STATISTIC
  statistic {
    buildId: 3
    elements {
      name: "avgDownstreamProcessingDelay0"
      value {
        type: TYPE_ANY_FLOAT
        fValue: 5.88194513321
      }
    }
    elements {
      name: "avgProcessAPIQueueDepth"
      value {
        type: TYPE_ANY_DOUBLE
        dValue: 1.00319715808
      }
    }

<<<...additional elements - truncated for tutorial...>>>

    elements {
      name: "processedUpstreamPackets"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 274493
      }
    }
  }
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same statistic query request.
```Python
from emanesh import ControlPortClient
from pprint import pprint

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    pprint(client.getStatistic(max([x[0] for x in manifest[max(manifest)]])))

finally:
    # terminate the connection
    client.stop()
```
[statistic-query-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-query-emanesh-api.py)

The above script produces the following output:
```
# ./statistic-query-emanesh-api.py 
{u'avgDownstreamProcessingDelay0': (5.87843656539917, 9),
 u'avgProcessAPIQueueDepth': (1.0031934805400058, 10),
 u'avgProcessAPIQueueWait': (55.668575894206924, 10),
 u'avgTimedEventLatency': (0.0, 10),
 u'avgTimedEventLatencyRatio': (0.0, 10),
 u'avgUpstreamProcessingDelay0': (18.8712158203125, 9),
 u'numDownstreamBytesBroadcastGenerated0': (0L, 8),
 u'numDownstreamBytesBroadcastRx0': (11427288L, 8),
 u'numDownstreamBytesBroadcastTx0': (11427288L, 8),
 u'numDownstreamBytesUnicastGenerated0': (0L, 8),
 u'numDownstreamBytesUnicastRx0': (0L, 8),
 u'numDownstreamBytesUnicastTx0': (0L, 8),
 u'numDownstreamPacketsBroadcastDrop0': (0L, 8),
 u'numDownstreamPacketsBroadcastGenerated0': (0L, 8),
 u'numDownstreamPacketsBroadcastRx0': (30952L, 8),
 u'numDownstreamPacketsBroadcastTx0': (30952L, 8),
 u'numDownstreamPacketsUnicastDrop0': (0L, 8),
 u'numDownstreamPacketsUnicastGenerated0': (0L, 8),
 u'numDownstreamPacketsUnicastRx0': (0L, 8),
 u'numDownstreamPacketsUnicastTx0': (0L, 8),
 u'numUpstreamBytesBroadcastRx0': (101464002L, 8),
 u'numUpstreamBytesBroadcastTx0': (57252409L, 8),
 u'numUpstreamBytesUnicastRx0': (0L, 8),
 u'numUpstreamBytesUnicastTx0': (0L, 8),
 u'numUpstreamPacketsBroadcastDrop0': (123325L, 8),
 u'numUpstreamPacketsBroadcastRx0': (278194L, 8),
 u'numUpstreamPacketsBroadcastTx0': (154869L, 8),
 u'numUpstreamPacketsUnicastDrop0': (0L, 8),
 u'numUpstreamPacketsUnicastRx0': (0L, 8),
 u'numUpstreamPacketsUnicastTx0': (0L, 8),
 u'processedConfiguration': (0L, 8),
 u'processedDownstreamControl': (0L, 8),
 u'processedDownstreamPackets': (30952L, 8),
 u'processedEvents': (1800L, 8),
 u'processedTimedEvents': (0L, 8),
 u'processedUpstreamControl': (0L, 8),
 u'processedUpstreamPackets': (278194L, 8)}
```
###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example
Using *emanesh* to issue a statistic query uses the same message exchange outlined above. The *emanesh* client hides component build id mappings from the end user by using the NEM id and layer type to address specific components.
```
# emanesh node-1 get stat 1 transport
nem 1   transport  avgDownstreamProcessingDelay = 28.9216766357
nem 1   transport  avgProcessAPIQueueDepth = 1.00071573142
nem 1   transport  avgProcessAPIQueueWait = 49.6975858731
nem 1   transport  avgTimedEventLatency = 0.0
nem 1   transport  avgTimedEventLatencyRatio = 0.0
nem 1   transport  avgUpstreamProcessingDelay = 37.5757064819
nem 1   transport  numDownstreamBytesBroadcastGenerated = 0
nem 1   transport  numDownstreamBytesBroadcastRx = 10622384
nem 1   transport  numDownstreamBytesBroadcastTx = 10622384
nem 1   transport  numDownstreamBytesUnicastGenerated = 0
nem 1   transport  numDownstreamBytesUnicastRx = 0
nem 1   transport  numDownstreamBytesUnicastTx = 0
nem 1   transport  numDownstreamPacketsBroadcastDrop = 0
nem 1   transport  numDownstreamPacketsBroadcastGenerated = 0
nem 1   transport  numDownstreamPacketsBroadcastRx = 31126
nem 1   transport  numDownstreamPacketsBroadcastTx = 31126
nem 1   transport  numDownstreamPacketsUnicastDrop = 0
nem 1   transport  numDownstreamPacketsUnicastGenerated = 0
nem 1   transport  numDownstreamPacketsUnicastRx = 0
nem 1   transport  numDownstreamPacketsUnicastTx = 0
nem 1   transport  numUpstreamBytesBroadcastRx = 53222704
nem 1   transport  numUpstreamBytesBroadcastTx = 53222704
nem 1   transport  numUpstreamBytesUnicastRx = 0
nem 1   transport  numUpstreamBytesUnicastTx = 0
nem 1   transport  numUpstreamPacketsBroadcastDrop = 0
nem 1   transport  numUpstreamPacketsBroadcastRx = 155736
nem 1   transport  numUpstreamPacketsBroadcastTx = 155736
nem 1   transport  numUpstreamPacketsUnicastDrop = 0
nem 1   transport  numUpstreamPacketsUnicastRx = 0
nem 1   transport  numUpstreamPacketsUnicastTx = 0
nem 1   transport  processedConfiguration = 0
nem 1   transport  processedDownstreamControl = 0
nem 1   transport  processedDownstreamPackets = 0
nem 1   transport  processedEvents = 0
nem 1   transport  processedTimedEvents = 0
nem 1   transport  processedUpstreamControl = 14719
nem 1   transport  processedUpstreamPackets = 155736
```