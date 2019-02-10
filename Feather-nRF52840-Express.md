## Buy
* https://www.adafruit.com/product/4062

## Code
### Arduino
Setup (step-by-step)
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/arduino-bsp-setup

Setup (for experts)
* USB Driver for macOS, Windows: http://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* On macOS, after install, go to System Preferences > Security & Privacy > General > Allow ...
* On macOS 10.12.6 Sierra or higher, if above does not work, try this USB driver legacy version: http://community.silabs.com/t5/Interface-Knowledge-Base/Legacy-OS-Software-and-Driver-Packages/ta-p/182585
* Preferences > Additional Boards Manager URL: ```http://arduino.esp8266.com/stable/package_esp8266com_index.json```
* Tools > Board > Boards Manager... > esp8266 by ESP8266 Community
* Tools > Board > Adafruit Feather HUZZAH ESP8266
* Tools > Board > Flash Size > 4M (3M SPIFFS)
* Tools > Board > CPU frequency > 80 MHz
* Tools > Board > Upload Speed > 115200
* Tools > Port > ...

Language reference
* https://www.arduino.cc/reference/en/

## Pinout
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts

## Resources
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather
* https://github.com/adafruit/Fritzing-Library/ (for documentation of breadboard projects)