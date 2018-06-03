> Base protocol: HTTP  
> Type: Stateful  
> Parent: TCP Generic

## Introduction
a

## When to use
On networks where the only way to access the internet is a HTTP proxy that supports the CONNECT method.

> Hint: ??

## Configuration
```
[HTTP_CONNECT]
enabled = yes
serverport = 443
proxyip = 1.1.1.1
proxyport = 3128
```
### enabled
The value of this attribute is either _yes_ or _no_. If it was set to _yes_, then the module will be initiated when the framework is started.

### serverport
In server mode, this module fully acts like the _TCP Generic_ module. It spins up a _TCP Generic_ server, and the listening port will be the specified one.

### proxyip
Proxy server's IP address has to be provided here.

### proxyport
Proxy server's port has to be provided here.

## Firewall rules on the server

Allow incoming TCP connections to the _serverport_ that was configured the config file.