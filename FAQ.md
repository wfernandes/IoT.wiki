#FAQ

###How to subscribe to an mqtt broker?

```
mosquitto_sub -h test.mosquitto.org -p 1883 -t /wff/v1/sp1/sensors/ -q 1
```
Documentation for the above command is [here](http://mosquitto.org/man/mosquitto_sub-1.html) 