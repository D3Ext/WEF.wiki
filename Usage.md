The usage of **WEF** is really simple and good:

> Run as root
```sh
wef -h # To access the help panel
wef -i wlan0 # "-i" to especify the interface (not in monitor mode)
wef --interface wlan0 # Other way to especify the interface
wef --version # To view the program version
```

Once you are inside the framework, you can use a lot of functions and attacks.

You can type 'help' and you will see a panel with different commands and their descriptions. For example: verbose, scan, update, check...

I'm actually adding other utilities and attacks that don't use Wifi, like bluetooth jamming or GPS spoofing. 

At the start of the program, WEF does some checks and prints info (mac address, name and current mode) about the especified interface. And at the exit of the program it checks the monitor mode and reconfigures it, so you don't have to worry about starting of shutting down the interface.
***
