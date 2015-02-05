A plugin manifest XML file can be [generated](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-2#activity-2---demystifying-the-emane-shell) for every EMANE plugin. Plugin manifest XML provides information useful to applications that interact with EMANE.

The `emanesh.Manifest` module can be used to process plugin manifest XML and provides accessor methods to access plugin configuration, statistic and statistic table information. The information includes which configuration parameters are *running-state modifiable* and which statistics and statistic tables are *clearable*. Descriptions, data types and ranges are also detailed.

The following script uses the `emanesh.Manifest` to load all manifest XML found in the [default]( https://github.com/adjacentlink/emane/wiki/EMANE-Shell#-manifest-xml-search-path) installation location.

```Python
import os
import glob
from emanesh import Manifest,ManifestException
from pprint import pprint

# look to see if the EMANEMANIFESTPATH environment variable exists, if
# not use the default installation location
manifestpath = os.getenv('EMANEMANIFESTPATH',
                         '/usr/share/emane/manifest')

info = {}

# process all the XML files in the manifest path locations
for directory in manifestpath.split(':'):
    for manifestXML in glob.glob("%s/*.xml" % directory):
        try:
            # create a Manifest instance for each file
            manifest = Manifest(manifestXML)
            info[manifest.getName()] = manifest
        except ManifestException:
            pass
            
if not info:
    print "warning: no plugin manifest XML loaded. Check EMANEMANIFESTPATH."
    exit(1)

# show the modifiable configuration, clearable statistics and
# tables and txpower configuration info for the emane phy
if 'emanephy' in info:
    emanephy = info['emanephy']

    print '-' * 40,'\n','running-state modificable configuration\n','-' * 40
    pprint(emanephy.getModifiableConfiguration())
    print

    print '-' * 40,'\n','clearable statistics\n','-' * 40
    pprint(emanephy.getClearableStatistics())
    print
    
    print '-' * 40,'\n','clearable tables\n','-' * 40
    pprint(emanephy.getClearableTables())
    print

    print '-' * 40,'\n','txpower configuration info\n','-' * 40
    pprint(emanephy.getConfigurationInfo('txpower'))
```
[plugin-manifest-emanesh-api.py](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/plugin-manifest-emanesh-api.py)

The above script produces the following output:
```
# ./plugin-manifest-emanesh-api.py
---------------------------------------- 
running-state modificable configuration
----------------------------------------
['fixedantennagain', 'txpower']

---------------------------------------- 
clearable statistics
----------------------------------------
['processedDownstreamPackets',
 'processedUpstreamControl',
 'numDownstreamPacketsUnicastRx0',
 'numDownstreamBytesUnicastGenerated0',
 'numUpstreamBytesBroadcastTx0',
 'processedTimedEvents',
 'numUpstreamBytesBroadcastRx0',
 'numDownstreamPacketsBroadcastGenerated0',
 'avgDownstreamProcessingDelay0',
 'numDownstreamPacketsBroadcastRx0',
 'avgProcessAPIQueueWait',
 'processedConfiguration',
 'numUpstreamPacketsBroadcastRx0',
 'avgTimedEventLatencyRatio',
 'numDownstreamBytesBroadcastTx0',
 'processedUpstreamPackets',
 'numUpstreamBytesUnicastRx0',
 'numUpstreamPacketsBroadcastTx0',
 'numDownstreamBytesUnicastTx0',
 'avgUpstreamProcessingDelay0',
 'numDownstreamPacketsUnicastGenerated0',
 'numDownstreamBytesUnicastRx0',
 'numDownstreamPacketsBroadcastDrop0',
 'processedDownstreamControl',
 'numDownstreamPacketsUnicastTx0',
 'numDownstreamBytesBroadcastRx0',
 'avgProcessAPIQueueDepth',
 'numUpstreamBytesUnicastTx0',
 'numUpstreamPacketsUnicastRx0',
 'processedEvents',
 'numDownstreamBytesBroadcastGenerated0',
 'avgTimedEventLatency',
 'numDownstreamPacketsBroadcastTx0',
 'numDownstreamPacketsUnicastDrop0',
 'numUpstreamPacketsBroadcastDrop0',
 'numUpstreamPacketsUnicastTx0',
 'numUpstreamPacketsUnicastDrop0']

---------------------------------------- 
clearable tables
----------------------------------------
['BroadcastPacketAcceptTable0',
 'UnicastPacketDropTable0',
 'EventReceptionTable',
 'BroadcastPacketDropTable0',
 'UnicastPacketAcceptTable0']

---------------------------------------- 
txpower configuration info
----------------------------------------
{'default': True,
 'description': 'Defines the transmit power in dBm.',
 'maxOccurs': 1,
 'minOccurs': 1,
 'modifiable': True,
 'numeric': {'maxValue': '<<<...MAX_FLOAT - truncated for tutorial...>>>',
             'minValue': '<<<...-MAX_FLOAT - truncated for tutorial...>>>',
             'type': 'double'},
 'regex': '',
 'required': False,
 'values': ['0.000000']}
```

Plugin manifest XML is not to be confused with a Control Port [[manifest query|Manifest Query]]. The Control Port manifest query returns information about the NEMs that are running within the emulator and the components that compose them. The `Response.Query.Manifest.NEM.Component.plugin` string contains the name of the plugin. That name will match the name returned by `emanesh.Manifest.getName()` for a `Manifest` instance loaded with the respective plugin XML, thus providing the necessary mapping for client applications 