## Performing a deauth attack

First of all I start the tool, in my case the network interface is called ***wlan0*** so:

```sh
sudo wef -i wlan0
```

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/launch.png">

Then I type "enable" to enable monitor mode which is required to perform all attacks

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/wef-demo.png">

&nbsp;

After this I select the the deauthentication attack, by typing "1". It automatically proceeds to scan nearby APs on 2.4 GHz and 5 GHz as I have set it in my config file to do so (`frequency_band=auto`) so it automatically detects supported bands. Then I select my target and set the different attack options: deauth all clients (FF:FF:FF:FF:FF:FF), capture WPA/WPA2 handshakes and send 15 deauth frames

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/wef-demo2.png">

&nbsp;

Now a little resume with attack info appears and waits until [Enter] is pressed, then the attack starts. You can stop the attack anytime you want by pressing Ctrl+C

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/wef-demo3.png">

&nbsp;

Once it has finished, a simple log to help you keeping track of your attacks is stored as /usr/share/wef/main/logs/\<ap-name\>.log

If you want you can also change your MAC address (macchanger) by typing "mac" before doing any attack

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/randomize-mac.png">

&nbsp;

Here you can see some other commands

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/help-panel.png">

## Performing an EvilTwin attack

We start by selecting the 16 option, we scan nearby APs and select our target

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/evil-twin.png">

&nbsp;

After that we select the language of the captive portal and proceed to launch the attack

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/evil-twin2.png">

&nbsp;

Then, four windows are open with the different tools used to create the rogue AP (hostapd, dnsmasq, lighttpd and the last one which shows gathered passwords)

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/evil-twin3.png">

&nbsp;

And finally when someone introduces a password, it is shown on the bottom right window as you can see here

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/evil-twin4.png">




