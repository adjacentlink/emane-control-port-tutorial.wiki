The emulator control port will send an error response whenever an error occurs during request processing.

###<a name='Message Specification'></a> Message Specification
An error response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_ERROR`. The `Response.error.type` will either be `TYPE_ERROR_PARAMETER` to indicate there was an issue with the content of the request or `TYPE_ERROR_MALFORMED` to indicate the request was malformed. The `Response.error.description` contains a description of the error.

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

Below is a condensed message definition for an error response. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.
```protobuf
message Response
{
  message Error
  {
    // error type
    required ErrorType type = 1;

    // error description
    required string description = 2;
  }

  enum ResponseMessageType
  {
    TYPE_RESPONSE_ERROR = 3;
  }

  // message sequence number
  required uint32 sequence = 1;
  
  // reference sequence number corresponding to Request
  // message sequence number
  required uint32 reference = 2;
  
  // set to the appropriate Response message type
  required ResponseMessageType type = 3;

  // must be present when type == TYPE_RESPONSE_ERROR
  optional Error error = 6;
}
```
###<a name='Low-Level Example'></a> Low-Level Example
The below script attempts to clear a non existent statistic. Both the request and response messages are shown.
```Python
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
request.update.type = remotecontrolportapi_pb2.TYPE_UPDATE_STATISTICCLEAR

# set the target build id to the smallest build id component contained
# in the smallest NEM id running in the emulator
request.update.statisticClear.buildId = min([x.buildId for x in manifest[min(manifest)]])

# attempt to clear a non existent statistic
request.update.statisticClear.names.append('foo')

# set the Request sequence number
sequence += 1
request.sequence = sequence

print '-' * 25,'\n','request\n','-' * 25
print request

response = helpers.transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
[statistic-clear-error.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-clear-error.py)

The above script produces the following output:
```
------------------------- 
request
-------------------------
sequence: 2
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_STATISTICCLEAR
  statisticClear {
    buildId: 1
    names: "foo"
  }
}

------------------------- 
response
-------------------------
sequence: 2
reference: 2
type: TYPE_RESPONSE_ERROR
error {
  type: TYPE_ERROR_PARAMETER
  description: "Unknown statistic name: foo"
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
When using the `emanesh.ControlPortClient` module, errors are translated to `ControlPortException` instances.
```Python
from emanesh import ControlPortClient,ControlPortException

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    # attempt to clear non existent statistic
    client.clearStatistic(min([x[0] for x in manifest[min(manifest)]]),
                          ('foo',))

except ControlPortException, exp:
    print exp

finally:
    # terminate the connection
    client.stop()
```
[statistic-clear-error-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/statistic-clear-error-emanesh-api.py)

The above script produces the following output:
```
# ./statistic-clear-error-emanesh-api.py
Unknown statistic name: foo
```