## Intro
The framework should work on any Windows versions after Windows XP, but it was only tested on Windows 10 and Windows Server 2012 R2 - feedbacks are appreciated about other versions.

Windows does not have any default TAP/TUN devices, so we need to use the OpenVPN project's one (TAP-Windows NDIS 6), that can be downloaded from [here](https://openvpn.net/index.php/open-source/downloads.html) at the bottom, or you can compile it yourself after grabbing the source from [here](https://github.com/OpenVPN/tap-windows6).

**You need to run the tool and all commands below as Administrator.**

## Installation
In case you have already installed Python 3 (or 2.7 for branch python2.7) and pip and of course cloned the appropriate branch to your computer, then it is kind of easy to set up the tool. There are a few more steps, but do not worry at all.

Then install the requirements with pip:  
`# pip install -r misc/requirements_win.txt`

And finally install OpenVPN's TAP Driver (Tap-Windows NDIS 6) that can be downloaded from here: [OpenVPN TAP-Windows](https://openvpn.net/index.php/open-source/downloads.html)

## Setup
### Server side
Enable IP forwarding as Administrator:  
`reg add HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters /t REG_DWORD /v IPEnableRouter /d 1 /f`

Next, the NAT'ing have to be set up in the following way (this works both on Windows and Windows Server):
* Set _Routing and Remote Access_ service's Startup type to Automatic
* Start the _Routing and Remote Access_ service
* Go to the Network Adapter Settings
* Select the interface that has Internet access and will be used for routing packets (usually Ethernet)
* Right click, Properties, Sharing tab, and check the "Allow other network users to connect through this computer's Internet connection"
* Make sure that the interface have proper settings, the original IP address, the DNS is working and the computer still has Internet access

In case you have you have your Routing role installed or you fancy to install that on your Windows Server, you can follow these steps as well (but having done the above this is not necessary):
* Add _Routing_ role under Remote Services (this will install a lot other things like IIS)
* Go to _Administrative Tools_ and select _Routing and Remote Access_
* Right click on your server's name in the list on the left, select _Configure and Enable Routing and Remote Access_
* Select _Network address translation (NAT)_
* Select the interface that has Internet access
* DNS and DHCP: _I will set up name and address services later_
* Finish and it should be good to go.

After you have done the configuration below as well, you need to start the framework as **Administrator** in server mode as follows:  
`# python xfltreat.py`

### Client side
In client mode, there is not much to configure on the operating system, but the configuration file (_xfltreat.conf_) should match the configuration of the server side (module ports, authentication/encryption key etc.).
After you have done the configuration below as well, you need to start the framework as **Administrator** in client mode as follows:  
`# python xfltreat.py --client`

## Configuration

To configure the transport, encryption and authentication modules read the [Configuration](https://github.com/earthquake/XFLTReaT/wiki/Configuration) article.

## Errors
Unfortunately sometimes pip does not install the packages properly. In case there is an error about loading DLLs, like this:

`ImportError: DLL load failed: The specified module could not be found.`

Then the solution is to call the post install script:

`python scripts\pywin32_postinstall.py -install`