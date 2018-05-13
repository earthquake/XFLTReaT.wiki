The authentication modules provide the authentication feature on the transport modules. Just like the [transport](https://github.com/earthquake/XFLTReaT/wiki/Transport-modules) and [encryption](https://github.com/earthquake/XFLTReaT/wiki/Encryption-modules) modules these modules are plug and play too. Anything that was put into the _authentication/_ directory and has the right format can be used as an authentication module.

The framework supports two authentication modules at the moment:
* None
* Salted SHA2 512

### Module: none
Just like its name suggest this module provides no authentication. This comes handy when one debugs or develops for the framework.  
#### Configuration:
```
[Authentication]
module = none
```
> **Please do not use this module.** This module can be considered as a security vulnerability if configured since it provides no protection.

### Module: Salted SHA2 512
This module uses the salted SHA2 512 hash of a passphrase to authenticate against the server. In every authentication attempt the client grabs the passphrase from the configuration, generates a random salt value which is prepended to the shared secret and then will be hashed by the SHA2 function.  
Only the salted hash (which changes every time) is sent over the wire
#### Configuration:
```
[Authentication]
module = saltedsha512
key = VERY_STRONG_PASSPHRASE_WHICH_IS_LONG
```
> The key should be changed to long random passphrase. Both the server and clients must have the same shared secret set, otherwise the authentication will fail.