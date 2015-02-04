A Configuration Update Request message is sent to update one or more configuration parameter values of a specified component. A component is specified using its corresponding Build Id. One or more configuration parameters must be specified. Only configuration parameters that are *running-state* modifiable can be updated.

###<a name='Message Specification'></a> Message Specification
A Configuration Update Request is a Request message with the `Request.type` set to `TYPE_REQUEST_UPDATE` and the `Request.update.type` set to `TYPE_UPDATE_CONFIGURATION`. The `Request.update.configuration.buildId` must be set to the Build Id of the target component. The `Request.update.configuration.parameters` list may contain 1 or more configuration `Request.Update.Configuration.Parameter` instances. Each parameter contains a `name` and `values` list of `Any` instances. The `Request.sequence` should be set to the next sequence number in the client message stream.

Below is a condensed message definition for the Configuration Update Request message. For illustrative purposes, only those items relevant to configuration update requests have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```protobuf
message Request
{
  message Update
  {
    // Update component configuration parameters
    message Configuration
    {
      message Parameter
      {
        // configuration parameter name
        required string name = 1;
        
        // one or more configuration parameter values
        repeated Any values = 2;
      }
      
      // build id of the target component
      required uint32 buildId = 1;
      
      // one or more configuration parameters to update
      repeated Parameter parameters = 2;
    }
    
    // set to the appropriate Update type
    required UpdateMessageType type = 1;

    // must be present when type == TYPE_UPDATE_CONFIGURATION
    optional Configuration configuration = 2;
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
A Configuration Update Response is a Response message with the `Response.type` set to `TYPE_RESPONSE_UPDATE` and the `Response.update.type` set to `TYPE_UPDATE_CONFIGURATION`. The `Response.update.configuration.buildId` is set to the Build Id of the target component.

The `Response.sequence` is set to the next sequence number in the server message stream. The `Response.reference` is set to the sequence number of the associated client request.

Below is a condensed message definition for the Configuration Update Response message. For illustrative purposes, only those items relevant to configuration update responses have been shown. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.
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

  // must be present when type == TYPE_RESPONSE_UPDATE
  optional Update update = 5;
}
```

###<a name='Python Example'></a> Python Example
The below Python script sends a Configuration Update Request message to the emulator instance running on *node-1*, targeting the PHY layer of the lowest NEM Id present and updating the txpower to 30dBm. Both the request and response messages are output.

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

phyLayerBuildId = None

# find the PHY component build id for the lowest NEM instance
for buildId,componentType,_ in  manifest[min(manifest)]:
    if componentType == 'PHY':
        phyLayerBuildId =  buildId
        break

# increment sequence
sequence += 1

# retrieve current configuration to build a parameter type mapping
configurationTypes = helpers.getConfigurationTypes(sock,sequence,buildId)

# create a Request message
request = remotecontrolportapi_pb2.Request()

request.update.configuration.buildId = phyLayerBuildId

# set the Request sequence number
sequence += 1
request.sequence = sequence

# set the Request type
request.type = remotecontrolportapi_pb2.Request.TYPE_REQUEST_UPDATE

# set the Request Update type
request.update.type = remotecontrolportapi_pb2.TYPE_UPDATE_CONFIGURATION

# create a new configuration parameter 
parameter = request.update.configuration.parameters.add()

# set the parameter name
parameter.name = 'txpower'

# create an Any instance to hold the value
any = parameter.values.add()

# set the Any value and type
helpers.toAny(any,30, configurationTypes['txpower'])
    
print '-' * 25,'\n','request\n','-' * 25
print request

response = helpers.transaction(sock,request)

print '-' * 25,'\n','response\n','-' * 25
print response
```
The above script produces the following output:

```
#  ./configuration-update.py
------------------------- 
request
-------------------------
sequence: 3
type: TYPE_REQUEST_UPDATE
update {
  type: TYPE_UPDATE_CONFIGURATION
  configuration {
    buildId: 3
    parameters {
      name: "txpower"
      values {
        type: TYPE_ANY_DOUBLE
        dValue: 30
      }
    }
  }
}

------------------------- 
response
-------------------------
sequence: 3
reference: 3
type: TYPE_RESPONSE_UPDATE
```
###<a name='EMANE Shell Module Example'></a> EMANE Shell Module Example
Using the `emanesh.ControlPortClient` module you can issue the same Configuration Update Request:
```Python
#!/usr/bin/env python
from emanesh import ControlPortClient

# create a control port connection to a running emulator instance
client = ControlPortClient('node-1',47000)

try:
    # retrieve the manifest
    manifest  = client.getManifest()

    phyLayerBuildId = None

    # find the PHY component build id for the lowest NEM instance
    for buildId,componentType,_ in  manifest[min(manifest)]:
        if componentType == 'PHY':
            phyLayerBuildId =  buildId
            break

    # build a mapping of parameter names to data types
    parameterType = {}

    for name,values in client.getConfiguration(phyLayerBuildId).items():
        if values:
            # second values tuple item is the data type
            parameterType[name]=values[0][1]

    # update the phy rxpower setting - updateConfiguration wants a
    # list of (name,data type,values) entries
    client.updateConfiguration(phyLayerBuildId,
                               (('txpower',parameterType['txpower'],(30,)),))

finally:
    # terminate the connection
    client.stop()
```

###<a name='EMANE Shell Command Example'></a> EMANE Shell Command Example

Using *emanesh* to issue a configuration update message uses the same message exchange outlined above. The *emanesh* client hides component Build Id mappings from the end user by using the NEM Id and layer type to address specific components.
```
# emanesh node-1 set config 1 phy txpower=30
nem 1   phy  configuration updated
```