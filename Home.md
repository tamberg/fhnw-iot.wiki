# IoT Engineering Wiki
The Wiki contains hardware instructions which are referenced by lessons.

Found a typo or something missing? [Submit an issue](./../issues).
## Development Tools

* [Arduino](./Arduino)
* [VS Code](./VS-Code)

## Hardware

### Linux computers
* [Raspberry Pi Zero W](./Raspberry-Pi-Zero-W) with Wi-Fi & BLE

### Microcontrollers
* [Feather Huzzah ESP8266](./Feather-Huzzah-ESP8266) with Wi-Fi
* [Feather nRF52840 Express](./Feather-nRF52840-Express) with BLE

### Extensions
* [FeatherWing RFM95W](./FeatherWing-RFM95W) LoRaWAN
* [Grove Shield for Feather](./Grove-Adapters#grove-shield-for-feather)
* [Grove Base Hat for Raspberry Pi](./Grove-Adapters#grove-base-hat-for-raspberry-pi)

### Grove Sensors
* [Button](https://github.com/tamberg/fhnw-iot/wiki/Grove-Sensors#button)
* [Light Sensor v1.2](https://github.com/tamberg/fhnw-iot/wiki/Grove-Sensors#light-sensor-v12)
* [Rotary Angle Sensor](https://github.com/tamberg/fhnw-iot/wiki/Grove-Sensors#rotary-angle-sensor)
* [Temperature & Humidity Sensor](https://github.com/tamberg/fhnw-iot/wiki/Grove-Sensors#temperature--humidity-sensor)
* [Ultrasonic Ranger](https://github.com/tamberg/fhnw-iot/wiki/Grove-Sensors#ultrasonic-ranger)

### Grove Actuators
* [4-Digit Display](https://github.com/tamberg/fhnw-iot/wiki/Grove-Actuators#4-digit-display)
* [Buzzer](https://github.com/tamberg/fhnw-iot/wiki/Grove-Actuators#buzzer)
* [Chainable RGB LED](https://github.com/tamberg/fhnw-iot/wiki/Grove-Actuators#chainable-rgb-led)

## Platforms
### ThingSpeak
https://thingspeak.com/
* POST http://api.thingspeak.com/update?key=WRITE_API_KEY&field1=42
* GET http://api.thingspeak.com/channels/CHANNEL_ID/feed.json?key=READ_API_KEY 
* E.g. https://bitbucket.org/tamberg/iotworkshop/src/tip/Bash/thingspeak-cputemp/

### Dweet.io
http://dweet.io/
* POST|GET https://dweet.io/dweet/for/THING_NAME?name=value
* POST|GET https://dweet.io/dweet/for/THING_NAME?name=value&name2=value2
* GET https://dweet.io/get/latest/dweet/for/THING_NAME

## Books
### Academic
* https://www.amazon.de/Building-Web-Things-Dominique-Guinard/dp/1617292680
* https://www.amazon.de/Technical-Foundations-IoT-Boris-Adryan/dp/163081251X
### Design
* https://www.amazon.de/Designing-Connected-Products-Consumer-Internet/dp/1449372562
* https://www.amazon.de/Smart-Things-Ubiquitous-Computing-Experience/dp/0123748992
### Makers
* https://www.amazon.de/Designing-Internet-Things-Adrian-McEwen/dp/111843062X
* https://www.amazon.de/Making-Things-Talk-Sensors-Networks/dp/1680452150 ([German](https://www.amazon.de/Making-Things-Talk-hören-fühlen/dp/386899162X))
### Future & History
* https://www.amazon.de/Epic-Struggle-Internet-Things-ebook/dp/B00N7EKIJ4
* https://www.amazon.de/Seeing-like-State-Certain-Condition/dp/0300078153
* https://www.amazon.de/Smarter-Homes-Technology-Change-Thinking/dp/148423362X