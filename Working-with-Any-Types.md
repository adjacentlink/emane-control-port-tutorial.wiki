The Control Port uses a special `Any` type to hold configuration, statistic and statistic table values. The `Any` type acts as a generic container for supported EMANE configuration and statistic data types. See [remotecontrolportapi.proto](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto) for the full specification.

```proto
// Any message is used to hold any of the allowable
// configuration parameter and statistic types
message Any
{
  enum AnyType
  {
    TYPE_ANY_INT8 = 1;
    TYPE_ANY_UINT8 = 2;
    TYPE_ANY_INT16 = 3;
    TYPE_ANY_UINT16 = 4;
    TYPE_ANY_INT32 = 5;
    TYPE_ANY_UINT32 = 6;
    TYPE_ANY_INT64 = 7;
    TYPE_ANY_UINT64 = 8;
    TYPE_ANY_FLOAT = 9;
    TYPE_ANY_DOUBLE = 10;
    TYPE_ANY_STRING = 11;
    TYPE_ANY_BOOLEAN = 12;
    TYPE_ANY_INETADDR = 13;
  }
  
  // Any data type
  required AnyType type = 1;
  
  // stores UINT8, UINT16 and UINT32
  optional uint32 u32Value = 2;

  // stores INT8, INT16 and INT32
  optional sint32 i32Value = 3;

  // stores UINT64
  optional uint64 u64Value = 4;

  // stores INT64
  optional sint64 i64Value = 5;

  // stores Float
  optional float fValue = 6;

  // stores Double
  optional double dValue = 7;

  // stores Boolean
  optional bool bValue = 8;

  // stores String and INET Addr
  optional string sValue = 9;
}
```

Two low-level helper `Any` conversion functions are provided as part of the tutorial. 

```Python
def fromAny(any):
    AnyEntry = collections.namedtuple('AnyEntry','value type')
    if any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_INT8:
        return AnyEntry(any.i32Value,'int8')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_UINT8:
        return AnyEntry(any.u32Value,'uint8')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_INT16:
        return AnyEntry(any.i32Value,'int16')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_UINT16:
        return AnyEntry(any.u32Value,'uint16')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_INT32:
        return AnyEntry(any.i32Value,'int32')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_UINT32:
        return AnyEntry(any.u32Value,'uint32')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_INT64:
        return AnyEntry(any.i64Value,'int64')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_UINT64:
        return AnyEntry(any.u64Value,'uint64')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_FLOAT:
        return AnyEntry(any.fValue,'float')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_DOUBLE:
        return AnyEntry(any.dValue,'double')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_STRING:
        return AnyEntry(any.sValue,'string')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_BOOLEAN:
        return AnyEntry(any.bValue,'boolean')
    elif any.type == remotecontrolportapi_pb2.Any.TYPE_ANY_INETADDR:
        return AnyEntry(any.sValue,'inetaddr')

def toAny(any,value,valueType):

    if valueType == 'int8':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_INT8
        any.i32Value = value
    elif valueType == 'uint8':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_UINT8
        any.u32Value = value
    elif valueType == 'int16':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_INT16
        any.i32Value = value
    elif valueType == 'uint16':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_UINT16
        any.u32Value = value
    elif valueType == 'int32':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_INT32
        any.i32Value = value
    elif valueType == 'uint32':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_UINT32
        any.u32Value = value
    elif valueType == 'int64':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_INT64
        any.i64Value = value
    elif valueType == 'uint64':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_UINT64
        any.u64Value = value
    elif valueType == 'float':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_FLOAT
        any.fValue = value
    elif valueType == 'double':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_DOUBLE
        any.dValue = value
    elif valueType == 'string':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_STRING
        any.sValue = value
    elif valueType == 'boolean':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_BOOLEAN
        any.bValue = value
    elif valueType == 'inetaddr':
        any.type = remotecontrolportapi_pb2.Any.TYPE_ANY_INETADDR
        any.sValue = value

    return any
```
[helpers.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/helpers.py)

The `emanesh.ControlPortClient` module will convert `Any` instances when returning them as part of [configuration](https://github.com/adjacentlink/emane-control-port-tutorial/wiki/Configuration-Query#-emane-shell-module-example), [statistic](https://github.com/adjacentlink/emane-control-port-tutorial/wiki/Statistic-Query#-emane-shell-module-example) and [statistic table](https://github.com/adjacentlink/emane-control-port-tutorial/wiki/Statistic-Table-Query#-emane-shell-module-example) queries. The converted values use a *2-tuple* representation: (\<value\>,\<type\>).

| Type   | `ControlPortClient` Type       | Index|
|--------|--------------------------------|------|
|int8    | ControlPortClient.TYPE_INT8    | 1    |
|uint8   | ControlPortClient.TYPE_UINT8   | 2    |
|int16   | ControlPortClient.TYPE_INT16   | 3    |
|uint16  | ControlPortClient.TYPE_UINT16  | 4    |
|int32   | ControlPortClient.TYPE_INT32   | 5    |
|uint32  | ControlPortClient.TYPE_UINT32  | 6    |
|int64   | ControlPortClient.TYPE_INT64   | 7    |
|uint64  | ControlPortClient.TYPE_UINT64  | 8    |
|float   | ControlPortClient.TYPE_FLOAT   | 9    |
|double  | ControlPortClient.TYPE_DOUBLE  | 10   |
|string  | ControlPortClient.TYPE_STRING  | 11   |
|bool    | ControlPortClient.TYPE_BOOLEAN | 12   |
|inetaddr| ControlPortClient.TYPE_INETADDR| 13   |

The `emanesh.ControlPortClient` module also requires the same *2-tuple* representation when [updating configuration](https://github.com/adjacentlink/emane-control-port-tutorial/wiki/Configuration-Update#-emane-shell-module-example).