# Introduction

Let's say there is a segregated network that can be only accessed over a jumpbox that has only SSH (port/22/tcp) open and everything else is firewalled. In this case using Nessus and other tools can be tricky, since all of these need to be installed on the jumpbox.  
Fortunately SSH supports port forwarding out of the box with the -L (local), -R (remote) and -D (dynamic) arguments. Combining these features with the power of the XFLTReaT could make the penetration tester life a lot easier.

# Network
In this example we have:
* a network that is fully segregated (172.16.0.0/12)
* on that network there is a dual-homed Unix box with a running SSH service (172.16.100.10 and 192.168.100.10)
* a penetration tester who has access to the network (192.168.200.20)
* a few other virtual machines on the penetration testers machine, that are private and not exposed to the network for example NAT'd.