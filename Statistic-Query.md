A Statistic Query Request message is sent to retrieve one or more statistic element values of a specified component. A component is specified using its corresponding Build Id. Names of one or more statistic elements may be specified. If no statistic element names are specified, all of the component’s statistic element values will be returned.

###<a name='Message Specification'></a> Message Specification
A Statistic Query Request is a Request message with the `Request.type` set to `TYPE_REQUEST_QUERY` and the `Request.query.type` set to `TYPE_QUERY_STATISTIC`. The `Request.query.statistic.buildId` must be set to the Build Id of the target component. The `Request.query.statistic.names` list may contain 0 or more statistic element names to query. Specifying no names will result in all element values being returned. The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for the Statistic Query Request message. For illustrative purposes, only those items relevant to statistic query requests have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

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
    TYPE_REQUEST_UPDATE = 2;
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
A Statistic Query Response is a Response message with the `Response.type` set to `TYPE_RESPONSE_QUERY` and the `Response.query.type` set to `TYPE_QUERY_STATISTIC`. The `Response.query.statistic.buildId` is set to the Build Id of the target component. The `Response.query.statistic.elements` list contains 0 or more `Response.Query.Statistic.Element` entries. Each `Response.Query.Statistic.Element` contains a `name` and `value`.

The `Response.sequence` is set to the next sequence number in the server message stream. The `Response.reference` is set to the sequence number of the associated client request.

Below is a condensed message definition for the Statistic Query Response message. For illustrative purposes, only those items relevant to statistic query responses have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.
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
    TYPE_RESPONSE_UPDATE = 2;
    TYPE_RESPONSE_ERROR = 3;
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

###<a name='Python Example'></a> Python Example
The below Python script sends a Statistic Query Request message to the emulator instance running on *node-1*, targeting the larget Build Id of the largest NEM Id present and prints both the request and response messages:

```Python
#!/usr/bin/env python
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
    elements {
      name: "avgProcessAPIQueueWait"
      value {
        type: TYPE_ANY_DOUBLE
        dValue: 55.7486368895
      }
    }
    elements {
      name: "avgTimedEventLatency"
      value {
        type: TYPE_ANY_DOUBLE
        dValue: 0.0
      }
    }
    elements {
      name: "avgTimedEventLatencyRatio"
      value {
        type: TYPE_ANY_DOUBLE
        dValue: 0.0
      }
    }
    elements {
      name: "avgUpstreamProcessingDelay0"
      value {
        type: TYPE_ANY_FLOAT
        fValue: 18.8680000305
      }
    }
    elements {
      name: "numDownstreamBytesBroadcastGenerated0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamBytesBroadcastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 11275634
      }
    }
    elements {
      name: "numDownstreamBytesBroadcastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 11275634
      }
    }
    elements {
      name: "numDownstreamBytesUnicastGenerated0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamBytesUnicastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamBytesUnicastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsBroadcastDrop0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsBroadcastGenerated0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsBroadcastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 30542
      }
    }
    elements {
      name: "numDownstreamPacketsBroadcastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 30542
      }
    }
    elements {
      name: "numDownstreamPacketsUnicastDrop0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsUnicastGenerated0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsUnicastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numDownstreamPacketsUnicastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numUpstreamBytesBroadcastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 100110871
      }
    }
    elements {
      name: "numUpstreamBytesBroadcastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 56491811
      }
    }
    elements {
      name: "numUpstreamBytesUnicastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numUpstreamBytesUnicastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numUpstreamPacketsBroadcastDrop0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 121678
      }
    }
    elements {
      name: "numUpstreamPacketsBroadcastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 274493
      }
    }
    elements {
      name: "numUpstreamPacketsBroadcastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 152815
      }
    }
    elements {
      name: "numUpstreamPacketsUnicastDrop0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numUpstreamPacketsUnicastRx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "numUpstreamPacketsUnicastTx0"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "processedConfiguration"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "processedDownstreamControl"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "processedDownstreamPackets"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 30542
      }
    }
    elements {
      name: "processedEvents"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 1800
      }
    }
    elements {
      name: "processedTimedEvents"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
    elements {
      name: "processedUpstreamControl"
      value {
        type: TYPE_ANY_UINT64
        u64Value: 0
      }
    }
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
Using the `emanesh.ControlPortClient` module you can issue the same Statistic Query Request:
```Python
#!/usr/bin/env python
from emanesh import ControlPortClient
from pprint import pprint

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

# retrieve the manifest
manifest  = client.getManifest()

pprint(client.getStatistic(max([x[0] for x in manifest[max(manifest)]])))
                        
# terminate the connection
client.stop()     
```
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

Using *emanesh* to issue a statistic query message uses the same message exchange outlined above. The *emanesh* client hides component Build Id mappings from the end user by using the NEM Id and layer type to address specific components.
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