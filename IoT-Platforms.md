These platforms are used in the course.
## Dweet.io
* http://dweet.io/
* POST https://dweet.io/dweet/for/THING_NAME?name=value
* POST https://dweet.io/dweet/for/THING_NAME?name=value&name2=value2
* GET https://dweet.io/get/latest/dweet/for/THING_NAME
* GET https://dweet.io/get/dweets/for/THING_NAME

## IFTTT
* https://ifttt.com/
* https://ifttt.com/maker_webhooks

## Node-RED
* https://nodered.org

## ThingSpeak
* https://thingspeak.com/
* POST http://api.thingspeak.com/update?key=WRITE_API_KEY&field1=42
* GET http://api.thingspeak.com/channels/CHANNEL_ID/feed.json?key=READ_API_KEY 
### Arduino
* Library: Sketch > Include Library > Manage Libraries... >ThingSpeak > Install
* Example: File > Examples > ThingSpeak > ESP8266 > WriteMultipleFields.ino
### Curl
* <pre>$ curl -vX POST "http://api.thingspeak.com/update?key=WRITE_API_KEY&field1=42"</pre>
* <pre>$ curl http://api.thingspeak.com/channels/CHANNEL_ID/feed.json?key=READ_API_KEY</pre>
### Raspberry Pi
* https://bitbucket.org/tamberg/iotworkshop/src/tip/Bash/thingspeak-cputemp/