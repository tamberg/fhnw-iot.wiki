## Buy
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/ (~15$)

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
### Javascript
* https://nodejs.org/
#### Install
* https://www.instructables.com/id/Install-Nodejs-and-Npm-on-Raspberry-Pi/<pre>
    $ wget https://nodejs.org/dist/v8.15.1/node-v8.15.1-linux-armv6l.tar.gz
    $ tar -xzf node-v8.15.1-linux-armv6l.tar.gz
    $ cd node-v8.15.1-linux-armv6l/
    $ sudo cp -R * /usr/local/
    $ node -v
    v8.15.1</pre>
* Or https://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/<pre>
    $ curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
    $ sudo apt install -y nodejs
    $ node -v
    v11.9.0</pre>
#### Libraries & Examples
* https://www.npmjs.com/package/rpi-gpio
* https://nodejs.org/api/stream.html
* https://github.com/abandonware/noble (BLE Central)
* https://github.com/abandonware/bleno (BLE Peripheral)
### Python
* https://github.com/RPi-Distro/python-gpiozero
* https://github.com/Seeed-Studio/grove.py
* http://www.bluez.org/ (BLE)
### C (for experts)
* http://wiringpi.com/
* https://github.com/tamberg/fhnw-syspr/tree/v1.0

## Pinout
* https://pinout.xyz/
* https://pinout.xyz/pinout/uart
* https://pinout.xyz/pinout/wiringpi

## Setup
### IMG to SD card
https://www.raspberrypi.org/downloads/raspbian/ > Download [Stretch Lite](https://downloads.raspberrypi.org/raspbian_lite_latest) > Unzip IMG

Download a tool (file copy won't work) to burn the IMG to a SD card
- https://etcher.io/ (MacOS, Windows, Linux)
- https://github.com/RayViljoen/Raspberry-PI-SD-Installer-OS-X (Mac OSX, /dev/disk2s1)
- https://fedoraproject.org/wiki/Fedora_ARM_Installer#Download_.26_Install_-_1.1.1-8 (Windows)

Then, add a (empty) file called `ssh` to the `boot` partition of the SD card, to [enable SSH](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)

    $ cd /Volumes/boot
    $ touch ssh

And, to enable [access via USB, for the Zero](https://www.thepolyglotdeveloper.com/2016/06/connect-raspberry-pi-zero-usb-cable-ssh/) append `dtoverlay=dwc2` to `config.txt` with

    $ nano config.txt
    $ cat config.txt
    …
    dtoverlay=dwc2

Also for access via USB, add `modules-load=dwc2,g_ether` after `rootwait` in `cmdline.txt`

    $ nano cmdline.txt
    $ cat cmdline.txt
    … rootwait modules-load=dwc2,g_ether …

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

### Access your Pi
With _ssh_ (or [PuTTY](http://www.putty.org/) on Windows), default password _raspberry_

    $ ssh pi@192.168.0.42

Or, via USB, if there's only one Pi

    $ ssh pi@raspberrypi.local

Or [via FTDI Serial](http://makezine.com/2014/02/28/talking-to-the-raspberry-pis-serial-console-with-an-ftdi-breakout-board/) (up to Pi 2, or with [this fix for Pi 3](http://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3/)).

    3V3 (!), Pin 6 = GND, 8 = TX, 10 = RX

### Remotely access your Pi

Use a relay service like [Ngrok](https://ngrok.com/), [Pagekite](https://pagekite.net/) or [Yaler.net](http://yaler.net).

### MAC Address

<pre>$ cat /sys/class/net/wlan0/address</pre>

## Resources
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/
* https://learn.adafruit.com/series/learn-raspberry-pi
* http://www.tamberg.org/fhnw/2019/Syspr00Einfuehrung.pdf (p.21 ff.)