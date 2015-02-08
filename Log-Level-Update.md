A log level update is sent to change the log level of a running emulator instance.

###<a name='Message Specification'></a> Message Specification
A log level update request is a `Request` message with the `Request.type` set to `TYPE_REQUEST_UPDATE` and the `Request.update.type` set to `TYPE_UPDATE_LOGLEVEL`. The `Request.update.logLevel.level` must be set to a value in the range [0,4].

|Log Level | Value |
|----------|-------|
| None     | 0     | 
| Abort    | 1     |
| Error    | 2     |
| Info     | 3     |
| Debug    | 4     |


Below is a condensed message definition for a log level update request. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
 message Update
  {
    // Set the log level
    message LogLevel
    {
      // desired log level
      required uint32 level = 1;
    }

    // set to the appropriate Update type
    required UpdateMessageType type = 1;

    // must be present when type == TYPE_UPDATE_LOGLEVEL
    optional LogLevel logLevel = 5;
  }

  // Request message types
  enum RequestMessageType
  {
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
A log level update response is a `Response` message with the `Response.type` set to `TYPE_RESPONSE_UPDATE` and the `Response.update.type` set to `TYPE_UPDATE_LOGLEVEL`.

The `Response.sequence` is the server message stream sequence number and the `Response.reference` is the sequence number of the associated client request.

On a successful update, the update response message indicates completion of the update and contains no additional information.

Below is a condensed message definition for a log level update response. For illustrative purposes, only relevant items have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification. See [[Handling Errors]] for error response processing information.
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
    TYPE_RESPONSE_UPDATE = 2;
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

###<a name='Low-Level Example'></a> Low-Level Example
The below script sends a log level update to the emulator instance running on *node-1*, setting the log level to *DEBUG*. Both request and response messages are shown.

```Python
import socket
import helpers 
import emanesh.remotecontrolportapi_pb2 as remotecontrolportapi_pb2

# create a socket
sock = socket.socket()  

# connect to a running emulator instance
sock.connect(('node-1',47000))

# create a Request message
request = remotecontrolportapi_pb2.Request()

# set the Request type
request.type = remotecontrolportapi_pb2.Request.TYPE_REQUEST_UPDATE

# set the Request sequence number
request.sequence = 1

# set the Request Query type
request.update.type = remotecontrolportapi_pb2.TYPE_UPDATE_LOGLEVEL

# set the emulator log level to DEBUG
request.update.logLevel.level = 4

print '-' * 25,'\n','request\n','-' * 25
print request

response = helpers.transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
[log-level-update.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/log-level-update.py)

The above script produces the following output:

```
# python ./log-level-update.py
------------------------- 
request
-------------------------
sequence: 1
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_LOGLEVEL
  logLevel {
    level: 4
  }
}

------------------------- 
response
-------------------------
sequence: 1
reference: 1
type: TYPE_RESPONSE_UPDATE
update {
  type: TYPE_UPDATE_LOGLEVEL
}
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same log level update.
```Python
from emanesh import ControlPortClient

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # set the emulator log level to DEBUG
    client.setLogLevel(4)

finally:
    # terminate the connection
    client.stop()
```
[log-level-update-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/log-level-update-emanesh-api.py)

###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example
Using *emanesh* to issue a log level update uses the same message exchange outlined above. 
```
# emanesh node-1 loglevel 0
log level updated
```