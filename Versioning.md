The versioning of the framework is pretty simple. The are two branches:
* master
* next-version (recommended)

# master
This is a somewhat stable beta with all the basic modules ([TCP](https://github.com/earthquake/XFLTReaT/wiki/TCP-module), [UDP](https://github.com/earthquake/XFLTReaT/wiki/UDP-module), [ICMP](https://github.com/earthquake/XFLTReaT/wiki/ICMP-module), [SOCKS](https://github.com/earthquake/XFLTReaT/wiki/SOCKS-Proxy-module), [HTTP CONNECT Proxy support](https://github.com/earthquake/XFLTReaT/wiki/HTTP-CONNECT-Proxy-support)).
If you just want to taste the framework with no extra functionality, you should use this. Otherwise please use the **next-version** branch (see below)

### to get it the *master* branch
`# git clone https://github.com/earthquake/XFLTReaT`


# next-version
This is the development branch, which has all the cool stuff. Additional modules like [DNS](https://github.com/earthquake/XFLTReaT/wiki/DNS-module), [WebSocket](https://github.com/earthquake/XFLTReaT/wiki/WebSocket-module); [Authentication](https://github.com/earthquake/XFLTReaT/wiki/Authentication-modules); [MacOS(X) support](https://github.com/earthquake/XFLTReaT/wiki/MacOS(X)), etc.
It can be broken any time, but this one gives you the additional functionality that you are looking for.  

If you want to develop for the framework, you MUST use this branch and please make sure that you are following the [Development Guidelines](https://github.com/earthquake/XFLTReaT/wiki/Development-Guidelines).

This branch will be merged into the **master** branch whenever it gets into a state that is stable and good enough to release.

### to get it the *next-version* branch
```
# git clone https://github.com/earthquake/XFLTReaT
# git checkout next-version
```