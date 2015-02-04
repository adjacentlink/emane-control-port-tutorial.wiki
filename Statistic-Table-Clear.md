A Statistic Table Clear Update Request message is sent to clear one or more statistic tables of a specified component. A component is specified using its corresponding Build Id. One or more statistic tables may be specified. Only statistic tables with the *clearable* property may be cleared.

###<a name='Message Specification'></a> Message Specification
A Statistic Table Clear Update Request is a Request message with the `Request.type` set to `TYPE_REQUEST_UPDATE` and the `Request.update.type` set to `TYPE_UPDATE_STATISTICTABLECLEAR`. The `Request.update.statisticTableClear.buildId` must be set to the Build Id of the target component. The `Request.update.statisticTableClear.names` list may contain zero or more statistic table names to clear. If no statistic table names are specified, all *clearable* statistic tables will be cleared.

Below is a condensed message definition for the Statistic Table Clear Update Request message. For illustrative purposes, only those items relevant to statistic table clear update requests have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
  message Update
  {
    // Clear component statistic table values
    message StatisticTableClear
    {
      // build id of the target component
      required uint32 buildId = 1;

      // statistic table names to clear
      // specify none to clear all
      repeated string names = 2;
    }
    
    // set to the appropriate Update type
    required UpdateMessageType type = 1;

    // must be present when type == TYPE_UPDATE_STATISTICTABLECLEAR
    optional StatisticTableClear statisticTableClear = 4;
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

  // must be present when type == TYPE_REQUEST_UPDATE
  optional Update update = 4;
}
```
A Statistic Table Clear Update Response is a Response message with the `Response.type` set to `TYPE_RESPONSE_UPDATE` and the `Response.update.type` set to `TYPE_UPDATE_STATISTICTABLECLEAR`. The `Response.update.statisticTableClear.buildId` is set to the Build Id of the target component.

The `Response.sequence` is set to the next sequence number in the server message stream. The `Response.reference` is set to the sequence number of the associated client request.

Below is a condensed message definition for the Statistic Table Clear Update Response message. For illustrative purposes, only those items relevant to statistic table clear update responses have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.
```protobuf
message Response
{ 
  message Update
  {
    // update message type
    required UpdateMessageType type = 1;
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

}
```

###<a name='Python Example'></a> Python Example
The below Python script sends Statistic Table Clear Update Request messages to the emulator instance running on *node-1*, targeting all component statistic tables. All request and response messages are output.

```Python
#!/usr/bin/env python
import socket
import helpers 
import emanesh.remotecontrolportapi_pb2 as remotecontrolportapi_pb2

# create a socket
sock = socket.socket()  

# connect to a running emulator instance
sock.connect(('node-1',47000))

# set the Request sequence number
sequence = 1

# retrieve the manifest from the running emulator instance
manifest = helpers.getManifest(sock,sequence)

# create a Request message
request = remotecontrolportapi_pb2.Request()

# set the Request type
request.type = remotecontrolportapi_pb2.Request.TYPE_REQUEST_UPDATE

# set the Request Update type
request.update.type = remotecontrolportapi_pb2.TYPE_UPDATE_STATISTICTABLECLEAR

# clear all component statistics
for buildId in [component.buildId for layers in manifest.values() for component in layers]:
    request.update.statisticTableClear.buildId = buildId

    # set the Request sequence number
    sequence += 1
    request.sequence = sequence
    
    print '-' * 25,'\n','request\n','-' * 25
    print request

    response = helpers.transaction(sock,request)

    print '-' * 25,'\n','response\n','-' * 25
    print response
```
The above script produces the following output:

```
# ./statistic-table-clear.py 
------------------------- 
request
-------------------------
sequence: 2
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
  statisticTableClear {
    buildId: 1
  }
}

------------------------- 
response
-------------------------
sequence: 2
reference: 2
type: TYPE_RESPONSE_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
}

------------------------- 
request
-------------------------
sequence: 3
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
  statisticTableClear {
    buildId: 2
  }
}

------------------------- 
response
-------------------------
sequence: 3
reference: 3
type: TYPE_RESPONSE_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
}

------------------------- 
request
-------------------------
sequence: 4
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
  statisticTableClear {
    buildId: 3
  }
}

------------------------- 
response
-------------------------
sequence: 4
reference: 4
type: TYPE_RESPONSE_UPDATE
update {
  type: TYPE_UPDATE_STATISTICTABLECLEAR
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same Statistic Table Clear Update Requests:
```Python
#!/usr/bin/env python
from emanesh import ControlPortClient

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    # clear all component statistics
    map(client.clearTable,
        [component[0] for layers in manifest.values() for component in layers])

finally:
    # terminate the connection
    client.stop()
```

###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example

Using *emanesh* to issue a statistic table clear update message uses the same message exchange outlined above. The *emanesh* client hides component Build Id mappings from the end user by using the NEM Id and layer type to address specific components.
```
# emanesh node-1 clear table '*' all
nem 1   transport  tables cleared
nem 1   mac  tables cleared
nem 1   phy  tables cleared
```