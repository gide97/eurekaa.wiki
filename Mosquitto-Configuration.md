I use Linux to serve MQTT broker with mosquitto, please refer `https://mosquitto.org/download/`

In default mosquitto will serve mqtt over tcp on port 1883, but in my case I want to make the broker also serve websockets. 

## Repro Steps
1. Go to installation directory. If you using windows it is default installed on `C:\Program Files\Mosquitto`. In Linux go to `/etc/mosquitto`
2. Add this configuration on OEF

```
# Serve TCP
listener 1883          
protocol mqtt

# Serve websockets 
listener 9001
protocol websockets

# Low Security Level
allow_anonymous true
```

3. Restart Mosquitto service to make sure it is runs new configuration