Control Port messages are transmitted over a TCP connection established between the emulator and a client application. The emulator can support multiple simultaneous client connections. Each message is transmitted using length prefix framing, where the length of the message is sent as an unsigned 32-bit integer value (4 bytes) in network byte order preceding the transmission of the serialized message. The length prefix framing exists outside the Google Protocol Buffers specification and is used to delineate message boundaries in a data stream.

The emulator will serialize all messages sent from a single client.  Each request message will be fully handled, including sending the appropriate response message to the requesting client, before another message from the same client will be processed.

A helper function is used in the low-level examples throughout the tutorial, to handle message transactions. The `transaction` function handles message serialization and length prefix framing logic for both sending and receiving message.

```Python
def transaction(sock,request):
    msg = request.SerializeToString()

    sock.send(struct.pack("!L%ds" % len(msg),len(msg),msg))

    # wait for response
    buf = str()
    messageLengthBytes = 0
    response = None

    while True:
        if not messageLengthBytes:
            data = sock.recv(4-len(buf))

            if not len(data):
                break

            if buf == None:
                buf=data
            else:
                buf+=data

            if(len(buf) == 4):
                (messageLengthBytes,) = struct.unpack('!I',buf)
                buf = str()

        else:
            data = sock.recv(messageLengthBytes-len(buf))

            if not len(data):
                break

            if buf == None:
                buf=data
            else:
                buf+=data

            if(len(buf) == messageLengthBytes):
                response = remotecontrolportapi_pb2.Response()
                response.ParseFromString(buf)
                messageLengthBytes = 0
                buf = str()
                break

    return response
```
[emane-control-port-tutorial/examples/helpers.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/helpers.py)