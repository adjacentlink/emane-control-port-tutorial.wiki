A statistic table query is sent to retrieve one or more statistic tables associated with a specified component. A component is specified using its corresponding build id. Names of zero or more statistic tables may be specified. If no statistic table names are specified, all of the component’s statistic tables will be returned.

###<a name='Message Specification'></a> Message Specification
A statistic table query request is a `Request` message with the `Request.type` set to `TYPE_REQUEST_QUERY` and the `Request.query.type` set to `TYPE_QUERY_STATISTICTABLE`. The `Request.query.statisticTable.buildId` must be set to the build id of the target component. The `Request.query.statisticTable.names` list may contain zero or more statistic table names to query. Specifying no names will result in all tables being returned.

The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for a statistic table query request. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
  message Query
  {
    // Query the emulator for component statistic table values
    message StatisticTable
    {
      // build id of the target component
      required uint32 buildId = 1;
      
      // statistic table names to retrieve
      // specify none to retrieve all
      repeated string names = 2;
    }
    
    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_STATISTICTABLE
    optional StatisticTable statisticTable = 4;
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
A statistic table query response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_QUERY` and the `Response.query.type` set to `TYPE_QUERY_STATISTICTABLE`. The `Response.query.statisticTable.buildId` is set to the build id of the target component. The `Response.query.statisticTable.tables` list contains zero or more `Response.Query.StatisticTable.Table` entries. Each `Response.Query.StatisticTable.Table` contains a `name`, `rows` list and `labels` list. The `labels` item is a list of column name strings. The `rows` item is a list of `Response.Query.StatisticTable.Row` instances, where each row has a `values` list of `Any` instances ([[Working with Any Types]]).

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

Below is a condensed message definition for a statistic table query response. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification. See [[Handling Errors]] for error response processing information.
```protobuf
message Response
{ 
  message Query
  {
    // Query response with component statistic
    // table values
    message StatisticTable
    {
      message Table
      {
        message Row
        {
          // row of table values
          repeated Any values = 1;
        }
        
        // table name
        required string name = 1;

        // table rows
        repeated Row rows = 2;

        // table column labels
        repeated string labels = 3;
      }

      // build id of the target component
      required uint32 buildId = 1;

      // 0 or more statistic tables
      repeated Table tables = 2;
    }

    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_STATISTICTABLE
    optional StatisticTable statisticTable = 5;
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
The below script sends a statistic table query to the emulator instance running on *node-1*, targeting the largest build id of the largest NEM id present. Both the request and response messages are shown.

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
request.query.type = remotecontrolportapi_pb2.TYPE_QUERY_STATISTICTABLE

# for this example, set the target build id to the smallest build id
# component contained in the smallest NEM id running in the emulator
request.query.statisticTable.buildId = \
  max([x.buildId for x in manifest[max(manifest)]])

# query for two tables
request.query.statisticTable.names.append('BroadcastPacketAcceptTable0')
request.query.statisticTable.names.append('EventReceptionTable')

print '-' * 25,'\n','request\n','-' * 25
print request

response = transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
[statistic-table-query.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-table-query.py)

The above script produces the following output:
```
$ ./statistic-table-query.py
-------------------------
request
-------------------------
sequence: 2
type: TYPE_REQUEST_QUERY
query {
  type: TYPE_QUERY_STATISTICTABLE
  statisticTable {
    buildId: 3
    names: "BroadcastPacketAcceptTable0"
    names: "EventReceptionTable"
  }
}

------------------------- 
response
-------------------------
sequence: 2
reference: 2
type: TYPE_RESPONSE_QUERY
query {
  type: TYPE_QUERY_STATISTICTABLE
  statisticTable {
    buildId: 3
    tables {
      name: "BroadcastPacketAcceptTable0"
      rows {
        values {
          type: TYPE_ANY_UINT16
          u32Value: 1
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 36546
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 13498958
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 0
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 0
        }
      }
  
<<<...additional rows - truncated for tutorial...>>>

      labels: "NEM"
      labels: "Num Pkts Tx"
      labels: "Num Bytes Tx"
      labels: "Num Pkts Rx"
      labels: "Num Bytes Rx"
    }
    tables {
      name: "EventReceptionTable"
      rows {
        values {
          type: TYPE_ANY_UINT16
          u32Value: 100
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 900
        }
      }
      rows {
        values {
          type: TYPE_ANY_UINT16
          u32Value: 101
        }
        values {
          type: TYPE_ANY_UINT64
          u64Value: 900
        }
      }
      labels: "Event"
      labels: "Total Rx"
    }
  }
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same statistic table query.
```Python
from emanesh import ControlPortClient
from pprint import pprint

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    pprint(client.getStatisticTable(max([x[0] for x in manifest[max(manifest)]]),
                                    ('BroadcastPacketAcceptTable0',
                                     'EventReceptionTable')))

finally:
    # terminate the connection
    client.stop()
```
[statistic-table-query-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-table-query-emanesh-api.py)

The above script produces the following output:
```
# ./statistic-table-query-emanesh-api.py 
{u'BroadcastPacketAcceptTable0': ((u'NEM',
                                   u'Num Pkts Tx',
                                   u'Num Bytes Tx',
                                   u'Num Pkts Rx',
                                   u'Num Bytes Rx'),
                                  (((1, 4),
                                    (37553L, 8),
                                    (13871279L, 8),
                                    (0L, 8),
                                    (0L, 8)),
                                   ((2, 4),
                                    (0L, 8),
                                    (0L, 8),
                                    (37481L, 8),
                                    (13867391L, 8)),

<<<...additional rows - truncated for tutorial...>>>

                                   ((10, 4),
                                    (0L, 8),
                                    (0L, 8),
                                    (137L, 8),
                                    (52591L, 8)))),
 u'EventReceptionTable': ((u'Event', u'Total Rx'),
                          (((100, 4), (900L, 8)), ((101, 4), (900L, 8))))}
```
###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example
Using *emanesh* to issue a statistic table query uses the same message exchange outlined above. The *emanesh* client hides component build id mappings from the end user by using the NEM id and layer type to address specific components.
```
# emanesh node-1 get table 1 phy BroadcastPacketAcceptTable0 EventReceptionTable
nem 1   phy BroadcastPacketAcceptTable0
| NEM | Num Pkts Tx | Num Bytes Tx | Num Pkts Rx | Num Bytes Rx |
| 1   | 37697       | 13924527     | 0           | 0            |
| 2   | 0           | 0            | 37626       | 13921202     |
| 3   | 0           | 0            | 37637       | 13914863     |
| 4   | 0           | 0            | 37614       | 13904634     |
| 5   | 0           | 0            | 37603       | 13900905     |
| 6   | 0           | 0            | 37587       | 13894913     |
| 7   | 0           | 0            | 126         | 47922        |
| 8   | 0           | 0            | 130         | 49578        |
| 9   | 0           | 0            | 135         | 51739        |
| 10  | 0           | 0            | 137         | 52591        |

nem 1   phy EventReceptionTable
| Event | Total Rx |
| 100   | 900      |
| 101   | 900      |
```