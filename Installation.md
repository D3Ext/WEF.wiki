## Supported OS:

It is supported in **Kali Linux**, **Parrot OS**, **Ubuntu** and **Arch Linux**.

To install **WEF**, you can simply do it in just 3 commands:

> Run as root
```sh
git clone https://github.com/D3Ext/WEF
cd WEF
bash setup.sh
```

> One-liner
```sh
git clone https://github.com/D3Ext/WEF && cd WEF && bash setup.sh
```

Once you have executed the `setup.sh` wait until it finishes, it prepares your system to use WEF. The installer creates a directory structure under /opt/wef, where the content and necessary files are stored to easily access them.

## Arch Linux extra requirements

If you are using **Arch Linux** you also have to install some packages (of course you need to have the `blackarch` repository installed):

To add the `blackarch` repo you can do it easily:

```sh
# Only if necessary
curl -O https://blackarch.org/strap.sh
chmod +x strap.sh
sudo ./strap.sh
```

To install the necessary packages:

```sh
pacman -S base-devel libnl openssl ethtool util-linux zlib libpcap sqlite pcre hwloc cmocka net-tools wpa_supplicant tcpdump screen iw usbutils pciutils
```

## Customization

WEF it's totally customizable, if you want to add a custom template for the Evil Twin attack you can create a folder with the name of your template in /opt/wef/main/templates/name-of-the-template/ and adding the login page and files to it, and when you're prompted to choose one of the template that came with the framework, you can use the name that you have chosen before.

*\*Your login page must store the info of the victim into the file `credentials.txt` in the template folder\**