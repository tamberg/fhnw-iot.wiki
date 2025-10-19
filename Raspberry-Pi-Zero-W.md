## Buy
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/ (~15$)

## Setup
### Create a bootable SD card
#### Write the Raspberry Pi OS IMG to the SD Card
Use the _Raspberry Pi Imager_ tool to create a bootable SD card
- Install https://raspberrypi.org/downloads/ (MacOS, Windows, Linux)
- Select the _Raspberry Pi Zero_ as your device (which is a Pi Zero W)
- Select the _Raspberry Pi OS (other) > (Legacy, 32-bit) Lite_ image
- Chose the SD card as your storage and click _Next_ > _Edit Settings_
- On the _General_ tab, set a _hostname_ (e.g. _raspberrypi.local_)
- Then, create a _username_ (e.g. _pi_) and set a _password_
- Also configure the wireless LAN _SSID_ and _password_ 
- Keep the default _GB_ as your wireless LAN _country_
- On the _Services_ tab, enable _SSH_ and _Save_
- Say _Yes_, to apply OS customization
- Wait for the SD card to be ready
- Eject the SD card from your computer
- Insert it into the Pi, power it up and wait
- After ~5 minutes, try to [access your Pi](#access-your-pi).

<details>
<summary>Legacy instructions to configure and access a Pi via USB.</summary>

### Create a bootable SD card (legacy)
#### Write the Raspberry Pi OS IMG to the SD Card (legacy)
Use the Raspberry Pi Imager tool to create a bootable SD card
- Install https://raspberrypi.org/downloads/ (MacOS, Windows, Linux)
- Select the _Raspberry Pi OS (other) > (Legacy, 32-bit) Lite_ image
#### Enable SSH (legacy)
Create an _ssh_ marker file on the SD card
- The following file will enable _sshd_, the SSH daemon, on the Raspberry Pi
- Navigate to the disk drive named _boot_ and create an empty file named _ssh_ with<pre>
    $ cd /Volumes/boot
    $ touch ssh</pre>
    or on Windows, assuming the _boot_ drive is _E:_<pre>
    C:\> E:
    E:\> type nul > ssh</pre>
- Note: once _sshd_ is enabled, the Raspberry Pi will remove the _ssh_ file

#### Enable RNDIS (optional)
Edit configuration files on the SD card
- The following edits convert the Raspberry into a RNDIS USB device
- Open _config.txt_ and append _dtoverlay=dwc2_<pre>
    $ cd /Volumes/boot
    $ open config.txt
    $ cat config.txt
    …
    dtoverlay=dwc2</pre>
- Open _cmdline.txt_ and add _modules-load=dwc2,g_ether_ after _rootwait_<pre>
    $ open cmdline.txt
    $ cat cmdline.txt
    … rootwait modules-load=dwc2,g_ether …</pre>

#### Configure Wi-Fi (legacy)
- On the disk drive named _boot_, create a file named _wpa_supplicant.conf_<pre>
    $ cd /Volumes/boot
    $ nano wpa_supplicant.conf
- For file content and options, see [Configure Wi-Fi](#configure-wi-fi)

#### Connect via USB (legacy)
- Insert the SD card into the Raspberry Pi (it is the Pi's "hard disk")
- Connect the USB cable, use the left USB connector on the Raspberry Pi

### Get USB access from Windows (optional)
#### Install RNDIS driver on Windows
- Download http://web1.moddevices.com/shared/mod-duo-rndis.zip<br/>
  (see https://forum.moddevices.com/t/rndis-driver-for-windows-10/299 or https://modclouddownloadprod.blob.core.windows.net/shared/mod-duo-rndis.zip)
- Open device management (_WINDOWS-R_, type _cmd_, _RETURN_, type _devmgmt.msc_, _RETURN_)
- Find the new USB device in the device tree (e.g. COM3, usually showing a warning)
- Right click the USB device, click _Update driver software..._
- Choose _Install from disk_, select the _mod-duo-rndis.zip_ downloaded above (or follow https://www.circuitbasics.com/raspberry-pi-zero-ethernet-gadget/)
- The USB device should now show up as an _RNDIS_ device

#### Install Bonjour 3.x on Windows
- Download iTunes installer https://www.apple.com/itunes/download/win64
- Unpack the installer EXE/ZIP, find the _Bonjour64.msi_ installer inside
- Run _Bonjour64.msi_, select Bonjour uninstall old version
- Run _Bonjour64.msi_, select Bonjour install *3.0*

#### Share Internet to RNDIS
- _Wi-Fi > Properties > Sharing > [✓] Allow_

### Get USB access from Mac (optional)
#### Share Internet to RNDIS
- _System Preferences > Sharing > [✓] Internet_
- _Sharing_ > Share your connection from: _Wi-Fi_ to computers using _RNDIS Ethernet Gadget_

### Get USB access from Linux (optional)
#### Share Internet to RNDIS
- https://superuser.com/questions/1150562/how-to-connect-to-a-raspberry-pi-zero-to-an-ubuntu-laptop-by-usb/1219319#1219319

### Find your Pi
To find your Pi Zero via USB (if Internet Sharing is enabled), type

    $ dns-sd -G v4 raspberrypi.local

Or, use _ifconfig_ (or _ipconfig_ on Windows) you find the local IP prefix, e.g. 192.168.0.

    $ ifconfig
    en0: flags…
        ether…
        inet6…
        inet 192.168.0.23
        …

Then use [nmap](https://nmap.org/download.html) to scan the subnet, e.g.

> Note: make sure port scanning is fine with the local network admin, e.g. at FHNW it's not allowed.

    $ nmap 192.168.0.0-255 -p22
    Nmap scan report for 192.168.0.42
    …
    22/tcp open  ssh

</details>

### Access your Pi
With _ssh_ (or [PuTTY](http://www.putty.org/) on Windows) and the user (e.g. _pi_), hostname (e.g. _raspberrypi_) and password you set [above](#create-a-bootable-sd-card):

    $ ssh pi@raspberrypi.local

Or, if you know the local IP address of the device, e.g. 192.168.0.42:

    $ ssh pi@192.168.0.42

Or [via FTDI Serial](http://makezine.com/2014/02/28/talking-to-the-raspberry-pis-serial-console-with-an-ftdi-breakout-board/) (up to Pi 2, or with [this fix for Pi 3](http://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3/)).

    3V3 (!), Pin 6 = GND, 8 = TX, 10 = RX

### Remotely access your Pi

Use a relay service like [Ngrok](https://ngrok.com/), [Pagekite](https://pagekite.net/) or [Yaler.net](http://yaler.net).

### Configure Wi-Fi
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

Open the Wi-Fi config file _wpa_supplicant.conf_ (or create it on the SD card)

    $ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

The file should contain the following content (using your credentials)

    country=UK
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
        ssid="MY_SSID"
        psk="MY_PASSWORD"
        key_mgmt=WPA-PSK
    }

Consider using the hashed version of psk, see output of

    $ sudo wpa_passphrase 'MY_SSID' 'MY_PASSWORD'

To activate the new config, type

    $ sudo ifconfig wlan0 up

### Configure interface priorities

To display the priority metric, use

    $ route -n

To change the priority metric (here wlan0 before usb0), type

    $ sudo nano /etc/dhcpcd.conf

    interface wlan0
        metric 200

    interface usb0
        metric 300

### Get the MAC Address

<pre>$ cat /sys/class/net/wlan0/address</pre>

### Install git
#### Install the git client
    $ sudo apt-get update
    $ sudo apt-get install git
    $ git

#### Configure git user
    $ git config --global user.email "USER_EMAIL"
    $ git config --global user.name "USER_NAME"

#### Create an SSH key
    $ ssh-keygen -t rsa -b 4096 -C "USER_EMAIL"
    $ eval "$(ssh-agent -s)"
    $ cat ~/.ssh/id_rsa.pub

#### Register the key
- Go to https://github.com/settings/keys<pre>
    User Icon > Settings > SSH and GPG keys > New SSH key > {Paste SSH key}</pre>

#### Store the key
    $ sudo apt-get install keychain
    $ keychain ~/.ssh/id_rsa
    $ . ~/.keychain/$HOSTNAME-sh

(Until next reboot)

## Tools
### SCP
#### Copy a file from the computer to the Pi
    $ scp -P 22 LOCAL_FILE pi@RASPI_IP:RASPI_PATH

#### Copy a file from the Pi to the computer
    $ scp -P 22 pi@RASPI_IP:RASPI_FILE LOCAL_PATH

## Code
### Java
#### Install
* https://www.raspberrypi.org/blog/oracle-java-on-raspberry-pi/<pre>
    $ sudo apt-get update && sudo apt-get install oracle-java7-jdk</pre>
* Optional: <pre>$ sudo apt-get install maven</pre>

#### Libraries & Examples
* http://pi4j.com/ (wiringPi wrapper in Java)<pre>
    $ curl -s get.pi4j.com | sudo bash</pre>
* http://pi4j.com/example/serial.html
* http://pi4j.com/example/control.html
### Javascript with Node.js
* https://nodejs.org/
#### Install Node.js
* Get the latest LTS (long term support) version from https://nodejs.org/en/download/ e.g. v20.18.0
* Or use a previous version from https://nodejs.org/en/download/releases/ (for compatibility)
* Use the following commands with the selected version<pre>
    $ wget https://unofficial-builds.nodejs.org/download/release/v20.18.0/node-v20.18.0-linux-armv6l.tar.gz
    $ tar -xzf node-v20.18.0-linux-armv6l.tar.gz
    $ cd node-v20.18.0-linux-armv6l
    $ sudo cp -R * /usr/local
    $ node -v</pre>

#### Install Noble (BLE Central)
* Update _apt-get_ with<pre>
    $ sudo apt-get update</pre>
* Install prerequisites with<pre>
    $ sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev</pre>
* Install the [abandonware fork](https://github.com/abandonware/noble) of _noble_ with<pre>
    $ npm install @abandonware/noble</pre>

#### Libraries & Examples
* https://www.npmjs.com/package/rpi-gpio
* https://nodejs.org/api/stream.html
* https://github.com/abandonware/noble (BLE Central)
* https://github.com/abandonware/bleno (BLE Peripheral)
### Python
* https://www.raspberrypi.org/documentation/linux/software/python.md (Installing Python packages)
* https://github.com/RPi-Distro/python-gpiozero
* https://github.com/Seeed-Studio/grove.py
* http://www.bluez.org/ (BLE)
### C
* http://wiringpi.com/
* https://github.com/tamberg/fhnw-syspr

## Pinout
* https://pinout.xyz/
* https://pinout.xyz/pinout/uart
* https://pinout.xyz/pinout/wiringpi

## Resources
* https://github.com/raspberrypi/linux
* https://github.com/raspberrypi/firmware
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/
* https://learn.adafruit.com/series/learn-raspberry-pi
* http://www.tamberg.org/fhnw/2019/Syspr00Einfuehrung.pdf (p.21 ff.)