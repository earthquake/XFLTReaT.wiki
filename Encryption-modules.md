The encryption modules supposed to take care of the encryption of the data streams. At this stage only three different modules are supported, but the framework allows to extend this list and create new modules.  

The default modules are based on the _cryptography_ python package which support both Python 2.7 and 3. Assuming that this package was coded in a secure manner, the encryption modules should provide decent security for the users. For the details and disclaimers please see the modules below.

This part of the framework is really delicate and should be transparent for the [transport](https://github.com/earthquake/XFLTReaT/wiki/Transport-modules) modules. Since the transport protocols and their payloads are usually limited, therefore every byte matters (just think about DNS). Wasting a byte or couple of bytes could drastically decrease the throughput of the module and the usability.

Having said that all modules should be robust, have a low overhead, based on a stream cipher and ideally use Elliptic-curve Diffie-Hellman for key exchange and a symmetric algorithm to encrypt.

At the moment only three encryption modules (two really) are supported:
* [None](https://github.com/earthquake/XFLTReaT/wiki/None-encryption-module) - provides no encryption
* [Basic](https://github.com/earthquake/XFLTReaT/wiki/Basic-encryption-module) - the default - provides reasonable security
* [Advanced](https://github.com/earthquake/XFLTReaT/wiki/Advanced-encryption-module) - provides the best security

### Measurement
50mbps net 
none - 5.75MB/s - 30% CPU util
basic - 3.5MB/s - 70% CPU util