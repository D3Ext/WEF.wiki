## How to install

It is supported and tested in **Kali Linux**, **Parrot OS** and **Arch Linux**.

To install **WEF**, you can simply do it in 3 commands:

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

<img src="https://raw.githubusercontent.com/D3Ext/WEF/main/images/installation.png">

Once you have executed the `setup.sh` wait until it finishes, it prepares your system to use WEF. The installer creates a directory structure under `/opt/wef/`, where the content and necessary files are stored to easily access them. The structure it follows is this:

```
/opt/wef/:
  cache/
  main/
      captures/
      captive-portals/
      logs/
      wordlists/
```

## Arch Linux requirements

If you are using ***Arch Linux*** (or any other Arch based distro) you also have to install some packages (of course you need to have the `blackarch` repository installed):

To install necessary packages:

```sh
pacman -S base-devel libnl openssl ethtool util-linux zlib libpcap sqlite pcre hwloc cmocka net-tools wpa_supplicant tcpdump screen iw usbutils pciutils
```
