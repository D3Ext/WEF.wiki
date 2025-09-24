## Custom captive portals

If you want to set up an Evil Twin attack with a custom site template (i.e. Google login), you can. WEF allows custom templates, you only have to select it when it asks to use pre-built or custom templates. Then you type the path to the template where it is stored and it should work. Just make sure the template works by its own before doing anything. You will obviously have to verify manually if the clients introduced any kind of information.

## Headless setup

WEF also is designed to work on a headless setup. To configure this you will need to set `airmon_check_kill` to `false` in the configuration file (`~/.config/wef/wef.cnf`). This will prevent from executing `airmon check kill` when enabling monitor mode so that `wpa_supplicant` and `NetworkManager` processes are not killed in order to maintain the connection to the headless setup. Essentially, this will change how the attacks and scans are done. For example, the APs scan will not launch a new window and instead will launch airodump-ng in the background and keep refreshing the results on the terminal.

However, this way of using WEF is more likely to break and is not recommended at all

## Docker

To run WEF on Docker you will need to build and use the Dockerfile. Once the Dockerfile is on the current directory, it can be built using the following command:

```sh
docker build --tag 'wef' .
```

Then you run the container by sharing the network adapter:

```sh
docker run --rm -it --privileged --net=host wef
```

Afterwards, you should be able to use WEF.

## Working with 5 GHz

As long as your network adapter supports 5 GHz, WEF is fully compatible with 2.4 GHz and 5 GHz. Once you select an attack to perform, the tool will scan the nearby APs based on your configuration file (`~/.config/wef/wef.cnf`), especifically based on the `enable_5ghz` value which can be set to "true". It is recommended to enable it as it will detect if 5Ghz is supported by your network adapter, ignoring it if not available.

## Reports

When an attack finishes, you are prompted to generate a report. It contains useful information like the attack date, the channel, the target, the result, etc in a pretty good template. **It is just done locally on user side**.

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/report-example.png">

### PDF Reports

As mentioned, this HTML reports can easily be converted to PDF by using [wkhtmltopdf](https://wkhtmltopdf.org/). It is as easy as providing the input and output file like this:

```sh
wkhtmltopdf report.html report.pdf
```

## PMKID attack

**hcxtools** output is a bit confusing if you are not acquainted with it so you should know what everything means before launching the attack, this is the legend:

```
real time display:
 R = + AP display:     AP is in TX range or under attack
 S = + AP display:     AUTHENTICATION KEY MANAGEMENT PSK
 P = + AP display:     got PMKID
 1 = + AP display:     got EAPOL M1 (CHALLENGE)
 3 = + AP display:     got EAPOL M1M2M3 (AUTHORIZATION)
 E = + CLIENT display: got EAP-START MESSAGE
 2 = + CLIENT display: got EAPOL M1M2 (ROGUE CHALLENGE)
```

This attack may break and not work after some time as the project **hcxtools** is still in continuous development and the tools parameters may change leading to potential errors. If this happens, open an issue and I will try to re-implement it as soon as possible.

## What is VIF?

If you have experimented errors during the EvilTwin attack, and deauthentication is not working that could be due to a VIF problem. During the EvilTwin, the physical card is divided into 2 logical cards so if your adapter does not support this, it will cause errors.

This is often due to hardware limitations, mostly caused by the chipset. If you want to get a good Wi-Fi adapter you should probably buy some of the newest **Alfa** adapters which usually use **Mediatek** chipsets and generally work fine without major problems.

However, if you want to manually check if your network adapter supports it, execute `sudo iw list | grep "Supported interface modes" -A 8` and if you see **"AP/VLAN"** in output it means your network adapter allows VIF. You must see "AP/VLAN" not only "AP".

## Online handshake cracking

WEF supports online cracking with [WPA-SEC](https://wpa-sec.stanev.org/). You can use `crack_online <file.cap>` to upload a network capture which contains a handshake to WPA-SEC. To do this you will need a private API key which you can easily get for free by signing up, once you have the key you just have to add it to the configuration file `~/.config/wef/wef.cnf`.

After some time you should check if the submitted handshakes have been cracked or not, and for that you simply have to use `check_online` and it will retrieve the cracked handshakes (if at least one was cracked).

**WPA-SEC is a distributed WPA PSK auditor** so please have in mind that all the work is done by volunteers so it is likely to be slow.

## Auto PWN mode

This mode performs multiple attacks in order to catch the handshake or directly discover the WPA key of the targeted access point. How is this done? It starts by checking if the target has WPS enabled, if so then it will proceed with the WPS attacks as they would directly lead to obtaining the password in case the attacks success. Obviously, if any of the WPS attacks success then the process will stop.

Afterwards, it will try to catch the PMKID handshake as it is much less noiser than deauthenticating a whole AP. And finally if none of the other techniques worked, then it tries to deauthenticate the AP in order to catch the handshake.

Think of this mode like an automatic way of auditing a network but with minimum effort.

Note that the Evil Twin attack is not included as it requires much more configuration and the attacker should always know what is happening exactly.

## WEF + BSPWM

WEF launches multiple windows when scanning, attacking or doing other tasks. To do so it uses [xterm](https://en.wikipedia.org/wiki/Xterm), but when using [bspwm](https://github.com/baskerville/bspwm) as the Windows Manager, those windows will be launched in floating state to enhance working with multiple windows at a time.

In not using BSPWM as your Windows Manager, then nothing different will happen and the windows will be launched as always.

