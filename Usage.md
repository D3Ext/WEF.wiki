The usage of **WEF** is really simple and good:

First of all, to do this attacks you must have a network adapter that supports monitor mode.

> Run as root
```sh
wef -h # Access the help panel
wef -i wlan0 # Especify the interface (not in monitor mode)
wef --interface wlan0 # Other way of especifying the interface
wef --version # View the program version
wef -s -i wlan0 # Use the tool in spanish
```

Once you are inside the framework, you can use all the functions and attacks.

You can type 'help' and you will see a panel with different commands and their descriptions. For example: scan, inhibit, update...

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/wef-demo2.png">

How does it works?
At the start of the program, **WEF** does some checks and prints info (MAC address, name and current interface mode). And at the exit of the program it checks the monitor mode and reconfigures it, so you don't have to worry about enabling of disabling the monitor mode in your interface, WEF does it for you.

You can select them by typing the number or typing the name of the attack (Example: deauthentication, pmkid, evil twin...) To do the attacks you need to put the interface in monitor mode with the option 7, but the script detects the mode so if you don't have started it yet, you'll be notified.   

Once you select an attack to perform, the tool will scan the nearby APs based on your configuration file (/opt/wef/wef.cnf), after that you'll be asked to choose a target AP from the AP list. ***If you are using 2.4 and 5 Ghz at the same time and you want to attack an AP which have the same name for 2.4Ghz and 5Ghz networks, don't worry because WEF will automatically detect it and you'll be able to choose between them***

If during any moment of the attack you 

*\*You have to keep in mind that the Evil Twin attack routes the internet connection from your network to the generated AP, but if you are using a Virtual Machine instead of a native OS, the fake AP won't have internet connection. It's not a problem of the framework, because the `iptables` command doesn't routes properly the connections at least your OS is native and not a VM.\**

## Things to know

## Extra

*If you are using bspwm, you can add this line to your **bspwmrc** so the **xterm** windows is always launched in floating mode* (for a prettier design)

```
bspc rule -a XTerm state=floating
```
