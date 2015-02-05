A configuration query is sent to retrieve one or more configuration parameter values associated with a specified component. A component is specified using its corresponding build id. Names of one or more configuration parameters may be specified. If no configuration parameter names are specified, all of the component’s configuration parameter values will be returned.

###<a name='Message Specification'></a> Message Specification
A configuration query request is a `Request` message with the `Request.type` set to `TYPE_REQUEST_QUERY` and the `Request.query.type` set to `TYPE_QUERY_CONFIGURATION`. The `Request.query.configuration.buildId` must be set to the build id of the target component. The `Request.query.configuration.names` list may contain zero or more configuration parameter names to query. Specifying no names will result in all parameter values being returned.

The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for a configuration query request. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
  message Query
  {
    // Query the emulator for component configuration
    message Configuration
    {
      // build id of the target component
      required uint32 buildId = 1;

      // configuration parameter names to retrieve
      // specify none to retrieve all
      repeated string names = 2;
    }
    
    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_CONFIGURATION
    optional Configuration configuration = 2;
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
A configuration query response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_QUERY` and the `Response.query.type` set to `TYPE_QUERY_CONFIGURATION`. The `Response.query.configuration.buildId` is set to the build id of the target component. The `Response.query.configuration.parameters` list contains zero or more `Response.Query.Configuration.Parameter` entries. Each `Response.Query.Configuration.Parameter` contains a `name` and `values` list of `Any` instances ([[Working with Any Types]]). Configuration parameters may have one or more values.

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

Below is a condensed message definition for a configuration query response . For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification. See [[Handling Errors]] for error response processing information.

```protobuf
message Response
{ 
  message Query
  {
    // Query response with component configuration
    // parameter values
    message Configuration
    {
      message Parameter
      {
        // configuration parameter name
        required string name = 1;

        // configuration parameter value
        repeated Any values = 2;
      }
      
      // build id of the target component
      required uint32 buildId = 1;
      
      // 0 or more configuration parameters
      repeated Parameter parameters = 2;
    }

    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_RESPONSE_QUERY
    optional Query query = 4;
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
The below script sends a configuration query request message to the emulator instance running on *node-1*. Both the request and response messages are shown.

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
request.query.type = remotecontrolportapi_pb2.TYPE_QUERY_CONFIGURATION

# for this example, set the target build id to the smallest build id
# component contained in the smallest NEM id running in the emulator
request.query.configuration.buildId = \
  min([x.buildId for x in manifest[min(manifest)]])

print '-' * 25,'\n','request\n','-' * 25
print request

response = transaction(sock,request)

print '-' * 25,'\n','response
```
[configuration-query.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/configuration-query.py)

The above script produces the following output:
```
$ ./configuration-query.py
------------------------- 
request
-------------------------
sequence: 2
type: TYPE_REQUEST_QUERY
query {
  type: TYPE_QUERY_CONFIGURATION
  configuration {
    buildId: 1
  }
}

------------------------- 
response
-------------------------
sequence: 2
reference: 2
type: TYPE_RESPONSE_QUERY
query {
  type: TYPE_QUERY_CONFIGURATION
  configuration {
    buildId: 1
    parameters {
      name: "address"
      values {
        type: TYPE_ANY_INETADDR
        sValue: "10.100.0.1:0"
      }
    }
    parameters {
      name: "arpcacheenable"
      values {
        type: TYPE_ANY_BOOLEAN
        bValue: true
      }
    }

<<<...additional parameters - truncated for tutorial...>>>

    parameters {
      name: "mask"
      values {
        type: TYPE_ANY_INETADDR
        sValue: "255.255.255.0:0"
      }
    }
  }
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same configuration query request.
```Python
from emanesh import ControlPortClient
from pprint import pprint

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    # target the smallest build id component contained in the smallest
    # NEM id running in the emulator
    pprint(client.getConfiguration(min([x[0] for x in manifest[min(manifest)]])))

finally:                    
    # terminate the connection
    client.stop()
```
[configuration-query-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/configuration-query-emanesh-api.py)

The above script produces the following output:
```
# ./configuration-query-emanesh-api.py
{u'address': ((u'10.100.0.1:0', 13),),
 u'arpcacheenable': ((True, 12),),
 u'arpmodeenable': ((True, 12),),
 u'bitrate': ((0L, 8),),
 u'broadcastmodeenable': ((False, 12),),
 u'device': ((u'emane0', 11),),
 u'devicepath': ((u'/dev/net/tun', 11),),
 u'flowcontrolenable': ((False, 12),),
 u'mask': ((u'255.255.255.0:0', 13),)}
```

###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example

Using *emanesh* to issue a configuration query uses the same message exchange outlined above. The *emanesh* client hides component build id mappings from the end user by using the NEM id and layer type to address specific components.
```
$ emanesh node-1 get config 1 transport
nem 1   transport  address = 10.100.0.1:0
nem 1   transport  arpcacheenable = True
nem 1   transport  arpmodeenable = True
nem 1   transport  bitrate = 0
nem 1   transport  broadcastmodeenable = False
nem 1   transport  device = emane0
nem 1   transport  devicepath = /dev/net/tun
nem 1   transport  flowcontrolenable = False
nem 1   transport  mask = 255.255.255.0:0

```