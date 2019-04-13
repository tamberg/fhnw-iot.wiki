# coap
## Install CoAP-CLI
* https://github.com/mcollina/coap-cli/<pre>
$ sudo npm install coap-cli -g</pre>

# curl
## Install cURL
* https://curl.haxx.se > Download

# mqtt
## Install MQTT.js CLI
* https://github.com/mqttjs/MQTT.js<pre>
$ sudo npm install mqtt -g</pre>
## Usage
* Subscribe <pre>
$ mqtt sub -t 'mytopic' -h 'test.mosquitto.org'</pre>
* Publish <pre>
$ mqtt pub -t 'mytopic' -h 'test.mosquitto.org' -m 'Hello, world!'</pre>