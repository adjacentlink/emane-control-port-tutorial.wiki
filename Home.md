The *emane-control-port-tutorial* is a deep-dive into understanding how to interface with the [EMANE](https://github.com/adjacentlink/emane/wiki) Control Port. If you wish to run the examples in this tutorial, you can install the [EMANE Tutorial](https://github.com/adjacentlink/emane-tutorial) along with all of its dependencies and run [demonstration 3](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-3).

###<a name='Introduction'></a> Introduction

The [EMANE](https://github.com/adjacentlink/emane) Control Port provides client applications with access to query and update emulator state information. Clients connect to the Control Port using a [[TCP connection|Transmission Protocol]] and send and receive messages using a [Google Protocol Buffers](https://developers.google.com/protocol-buffers) message [specification](https://github.com/adjacentlink/emane/blob/master/src/libemane/remotecontrolportapi.proto).

This tutorial introduces the various Control Port features using Python. In addition to containing low-level message processing examples, higher-level examples using [EMANE Shell](https://github.com/adjacentlink/emane/wiki/EMANE-Shell) (*emanesh*) modules are shown. Although this tutorial uses Python, Control Port client applications can be written in any language with Protocol Buffers support.

###<a name='Control Port Features'></a> Control Port Features

The Control Port supports the following features:

* **Emulator Manifest Query** - Querying the emulator for a list of all instantiated NEMs along with their component build ids and plugin types.
* **Configuration Query/Update** - Querying the emulator for one or more configuration items associated with a specified component. Updating one or more configuration items associated with a specified component. Only configuration items that have the *running-state modifiable* property enabled may be updated.
* **Statistic Query/Clear** - Querying the emulator for one or more statistic values associated with a component. Clearing one or more statistic values associated with a component. Only statistics that have the *clearable* property enabled may be cleared.
* **Statistic Table Query/Clear** - Querying the emulator for one or more statistic tables associated with a component. Clearing one or more statistic tables associated with a component. Only statistic tables that have the *clearable* property enabled may be cleared.
* **Log Level Modification** - Changing the log level of the running emulator instance.

All Control Port requests are transactional. Either an entire request is processed without error or the state of the emulator remains unchanged.

###<a name='Using This Tutorial'></a> Using This Tutorial
It is recommended that the first time you proceed though this tutorial you follow the topic order listed in the sidebar. Each topic can be referenced individually and contains links to relevant information found on other pages.

You are encouraged to clone the *emane-control-port-tutorial* [git repo](https://github.com/adjacentlink/emane-control-port-tutorial) in order to experiment with the example scripts.

###<a name='Additional Resources'></a> Additional Resources

More information on EMANE can be found on the project [wiki](https://github.com/adjacentlink/emane/wiki).

More information on the EMANE Tutorial can be found on the tutorial [wiki](https://github.com/adjacentlink/emane-tutorial/wiki).