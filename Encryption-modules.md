The encryption modules supposed to take care of the encryption of the data streams. At this stage only three different modules are supported, but the framework allows to extend this list and create new modules.  

The default modules are based on the _cryptography_ python package which support both Python 2.7 and 3. Assuming that this package was coded in a secure manner, the encryption modules should provide decent security for the users. For the details and disclaimers please see the modules below.

This part of the framework is really delicate and should be transparent for the [transport](https://github.com/earthquake/XFLTReaT/wiki/Transport-modules) modules. Since the transport protocols and their payloads are usually limited, therefore every byte matters (just think about DNS). Wasting a byte or couple of bytes could drastically decrease the throughput of the module and the usability.

Having said that all modules should be robust, have a low overhead, based on a stream cipher and ideally use Elliptic-curve Diffie-Hellman for key exchange and a symmetric algorithm to encrypt.

At the moment only three encryption modules (two really) are supported:
* [None](https://github.com/earthquake/XFLTReaT/wiki/None-encryption-module) - provides no encryption
* [Basic](https://github.com/earthquake/XFLTReaT/wiki/Basic-encryption-module) - the default - provides reasonable security
* [Advanced](https://github.com/earthquake/XFLTReaT/wiki/Advanced-encryption-module) - provides the best security

### Performance penalty
Not surprisingly every extra functionality comes with a performance penalty. Encryption is a heavy stuff, it is quite CPU intense so the throughput will be decreased as well.  

**Before the wrong conclusion is made from the following example, the measurement was done by using the TCP module. Although the advance encryption module gives better security and its results are better, unfortunately it has an overhead, which makes it less desirable for low bandwidth modules like DNS.**  

The following measurement cannot be considered as accurate values, but it gives an idea about the utilization and throughput during using the tool in different ways:

* Without the tool
  * Downstream bandwidth: 54.63 Mbps
  * Upstream bandwidth: 3.03 Mbps
  * CPU Util: N/A
* Using the tool without encryption ([none](https://github.com/earthquake/XFLTReaT/wiki/None-encryption-module) module)
  * Downstream bandwidth: 51.55 Mbps
  * Upstream bandwidth: 2.90 Mbps
  * CPU Util: 17%
* Using the tool with encryption ([basic](https://github.com/earthquake/XFLTReaT/wiki/Basic-encryption-module) module)
  * Downstream bandwidth: 33.90 Mbps
  * Upstream bandwidth: 2.86 Mbps
  * CPU Util: 35%
* Using the tool with encryption ([advanced](https://github.com/earthquake/XFLTReaT/wiki/Advanced-encryption-module) module)
  * Downstream bandwidth: 42.19 Mbps
  * Upstream bandwidth: 2.81 Mbps
  * CPU Util: 35%

### Errors
In some cases an older version of the cryptography package is already installed for Python. If that version is older than the 2.0 then it could fail with the following error:  
`AttributeError: 'module' object has no attribute 'ChaCha20'`  

If this happens, it means that the package needs to be upgraded. The following command could fix the issue:  
`# pip install --upgrade cryptography`