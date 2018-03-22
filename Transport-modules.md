The soul of the framework is the transport modules. These modules are responsible for sending and receiving data over a tunnel.  
Every module has to support three different modes:
* Check
* Client
* Server

Find information about the functionality of the modes in this article: [The Framework](https://github.com/earthquake/XFLTReaT/wiki/The-framework).

At the moment these are the implemented transport modules:
* [TCP Generic](https://github.com/earthquake/XFLTReaT/wiki/TCP-Generic-module)
* [UDP Generic](https://github.com/earthquake/XFLTReaT/wiki/UDP-Generic-module)
* [ICMP](https://github.com/earthquake/XFLTReaT/wiki/ICMP-module)
* [SOCKS](https://github.com/earthquake/XFLTReaT/wiki/SOCKS-Proxy-module)
* [HTTP CONNECT](https://github.com/earthquake/XFLTReaT/wiki/HTTP-CONNECT-Proxy-module)
* [DNS PoC](https://github.com/earthquake/XFLTReaT/wiki/DNS-module)
* [WebSocket](https://github.com/earthquake/XFLTReaT/wiki/WebSocket-module)
* [SCTP](https://github.com/earthquake/XFLTReaT/wiki/SCTP-module)
* [RDP](https://github.com/earthquake/XFLTReaT/wiki/RDP-module)

The support matrix for the transport modules and the corresponding operating systems:  

![Support matrix](http://xfltreat.info/wiki/xfl-support.png?2)