Let's say Forwarder Node as Server

***

Server need to be configured at first. Please go to `app_src/app.py` Line `17, 18, 20` and change to your configuration
* Line 17: MQTT_BROKER_ADDR  = `<to IP address of MQTT broker>`
* Line 18: MQTT_BROKER_PORT  = `<to PORT of MQTT broker>`
* Line 20: SERIAL_COMM_PORT  = `<to RF module serial port>`

> About MQTT broker, I used mosquitto on my Raspberry Pi to simulate cloud broker. Why not on windows? Actually already have, but in some case my windows blocked my way to activate websocket port and I don't like ruin my windows system because of it. More detail about configure MQTT broker, just go to related page