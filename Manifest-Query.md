A manifest query is sent to the emulator in order to discover the NEMs and their associated components running within an emulator instance. Each component has a unique build id which is used to target components when issuing control port requests. In most situations, a client application will want to maintain a mapping between NEM components and build ids.

###<a name='Message Specification'></a> Message Specification

A manifest query request is a `Request` message with the `Request.type` set to `TYPE_REQUEST_QUERY` and the `Request.query.type` set to `TYPE_QUERY_MANIFEST`.

The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for a manifest query request. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.
```protobuf
message Request
{
  message Query
  {
    // set to the appropriate Query type
    required QueryMessageType type = 1;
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
A manifest query response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_QUERY` and the `Response.query.type` set to `TYPE_QUERY_MANIFEST`. The `Response.query.manifest.nems` is a list of `Response.Query.Manifest.NEM` instances. Each `NEM` instance contains an `id` and a `components` list of `Response.Query.Manifest.NEM.Component` instances. Each `Component` instance contains a `buildid`, `type` and `plugin`.

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

Below is a condensed message definition for a manifest query response. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification. See [[Handling Errors]] for error response processing information.

```protobuf
message Response
{ 
  message Query
  {
    // Query response with running component info
    message Manifest
    {
      message NEM
      {
        message Component
        {
          // component types
          enum ComponentType
          {
            TYPE_COMPONENT_MAC = 1;
            TYPE_COMPONENT_PHY = 2;
            TYPE_COMPONENT_SHIM = 3;
            TYPE_COMPONENT_TRANSPORT = 4;
          }
          // component build id
          required uint32 buildId = 1;
          
          // component type
          required ComponentType type = 2;

          // component plugin name
          required string plugin = 3;
        }
        
        // NEM id
        required uint32 id = 1;
        
        // Components comprising NEM
        // order represents NEM layer order
        repeated Component components = 2;
      }
      
      repeated NEM nems = 1;
    }

    // set to the appropriate Query type
    required QueryMessageType type = 1;

    // must be present when type == TYPE_QUERY_MANIFEST
    optional Manifest manifest = 2;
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
The below script sends a manifest query to the emulator instance running on *node-1*. Both request and response messages are shown.
```Python
import socket
from helpers import transaction
import emanesh.remotecontrolportapi_pb2 as remotecontrolportapi_pb2

# create a socket
sock = socket.socket()  

# connect to a running emulator instance
sock.connect(('node-1',47000))

# create a Request message
request = remotecontrolportapi_pb2.Request()

# set the Request sequence number
request.sequence = 42

# set the Request type
request.type = remotecontrolportapi_pb2.Request.TYPE_REQUEST_QUERY

# set the Request Query type
request.query.type = remotecontrolportapi_pb2.TYPE_QUERY_MANIFEST

print '-' * 25,'\n','request\n','-' * 25
print request

response = transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
[manifest-query.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/manifest-query.py)

The above script produces the following output:
```
$ ./manifest-query.py
------------------------- 
request
-------------------------
sequence: 42
type: TYPE_REQUEST_QUERY
query {
  type: TYPE_QUERY_MANIFEST
}

------------------------- 
response
-------------------------
sequence: 1
reference: 42
type: TYPE_RESPONSE_QUERY
query {
  type: TYPE_QUERY_MANIFEST
  manifest {
    nems {
      id: 1
      components {
        buildId: 1
        type: TYPE_COMPONENT_TRANSPORT
        plugin: "transvirtual"
      }
      components {
        buildId: 2
        type: TYPE_COMPONENT_MAC
        plugin: "ieee80211abgmaclayer"
      }
      components {
        buildId: 3
        type: TYPE_COMPONENT_PHY
        plugin: "emanephy"
      }
    }
  }
}
```

###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same manifest query.
```Python
from emanesh import ControlPortClient
from pprint import pprint

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest and print
    pprint(client.getManifest())

finally:
    # terminate the connection
    client.stop()
```
[manifest-query-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/manifest-query-emanesh-api.py)

The above script produces the following output:
```
# ./manifest-query-emansh-api.py 
{1: ((1, 'TRANSPORT', u'transvirtual'),
     (2, 'MAC', u'ieee80211abgmaclayer'),
     (3, 'PHY', u'emanephy'))}

```

###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example
Using *emanesh* to issue a manifest query uses the same message exchange outlined above. The *emanesh* client hides component build id mappings from the end user by using the NEM id and layer type to address specific components.
```
$ emanesh node-1 show
nem 1   transport(transvirtual) mac(ieee80211abgmaclayer) phy(emanephy)
```