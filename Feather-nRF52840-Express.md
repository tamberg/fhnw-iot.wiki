## Buy
* https://www.adafruit.com/product/4062

## Code
### Arduino
Setup (step-by-step)
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/arduino-bsp-setup

Setup (for experts)
* Preferences > Additional Boards Manager URL: ```https://www.adafruit.com/package_adafruit_index.json```
* Tools > Board > Boards Manager... > Adafruit nRF52 by Adafruit
* Linux (only):
    <pre>    $ sudo apt-get install python3
    $ pip3 install --user adafruit-nrfutil
    $ adafruit-nrfutil version
    adafruit-nrfutil version 0.5.3.post12</pre>
* Tools > Board > Adafruit Bluefruit nRF52840 Feather Express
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