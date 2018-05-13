The encryption modules supposed to take care of the encryption of the data streams. At this stage only three different modules are supported, but the framework allows to extend this list and create new modules.

This part of the framework is really delicate and should be transparent for the [transport](https://github.com/earthquake/XFLTReaT/wiki/Transport-modules) modules. Since the transport protocols and their payloads are usually limited, therefore every byte matters (just think about DNS). Wasting a byte or couple of bytes could drastically decrease the throughput of the module and the usability.

The module should be robust, ... low overhead, stream ciper, ECDH, symmetric

none
basic
enhanced

50mbps net 
none - 5.75MB/s - 30% CPU util
basic - 3.5MB/s - 70% CPU util