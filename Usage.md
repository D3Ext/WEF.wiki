The usage of **WEF** is really simple and good:

First of all, to do this attacks you must have a network adapter that supports monitor mode.

> Run as root
```sh
wef -h # To access the help panel
wef -i wlan0 # "-i" to especify the interface (not in monitor mode)
wef --interface wlan0 # Other way to especify the interface
wef --version # To view the program version
```

Once you are inside the framework, you can use a lot of functions and attacks.

You can type 'help' and you will see a panel with different commands and their descriptions. For example: verbose, scan, update, check...
***
<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/wef-demo2.png">

***

How does it works?
At the start of the program, **WEF** does some checks and prints info (mac address, name and current mode) about the especified interface. And at the exit of the program it checks the monitor mode and reconfigures it, so you don't have to worry about starting of shutting down the interface, WEF does it for you.

Then **WEF** prints the main attacks, you can select them by typing the number or typing the name of the attack (Example: deauthentication, pmkid, evil twin...) To do the attacks you need to put the interface in monitor mode with the option 7, but the script detects the mode so if you don't have started it yet, **WEF** notifies you.   


*\*You have to keep in mind that the Evil Twin attack routes the internet connection from your network to the generated AP, but if you are using a Virtual Machine instead of a native OS, the fake AP won't have internet connection. It's not a problem of the framework, because the `iptables` command doesn't routes properly the connections at least your OS is native and not a VM.\**

## Extra

*If you are using bspwm, you can add this line to your **bspwmrc** so the **xterm** windows is always launched in floating mode* (for a prettier design)

```
bspc rule -a XTerm state=floating
```
