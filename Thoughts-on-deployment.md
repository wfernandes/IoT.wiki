# Thoughts on Deployment

I just want to jot down some thoughts/ideas on how I would like to deploy this system.

## Sensor Processor
The sensor processor is something that needs to be connected with the sensors. If any changes need to be made to this component or any changes to the sensor config then it will have to be `scp`d directly on to it. In the event you have multiple sensor processors, then [Chef](https://www.chef.io/solutions/configuration-management/) and [Puppet](https://puppetlabs.com/solutions/configuration-management) could be of assistance.

## MQTT Broker
This needs to be somewhere accessible to both the sensor and notification processors. Currently, everything can be hosted locally and it would all work fine since the notification processor is the only thing that needs the internet.

## Notification Processor
The notification processor needs to be able to connect to the MQTT broker and the internet since it uses services like Twilio to send the notifications out.

## How to make this resilient?
If the notification processor could run as an app on a PaaS like Cloud Foundry, it would work in terms of scale. I could deploy multiple notification processors although some more work needs to be done in terms of tracking notifications sent [for issue #15](https://github.com/wfernandes/IoT/issues/15).

Also it needs to contact a MQTT broker via a service. Currently, such a service doesn't exist.

## Extended Work
I would like to investigate how hard it is to hook up a cloudfoundry app to a service like [CloudMQTT](https://www.cloudmqtt.com/) to automatically provision me an account so I can start using it with my notification processor. 

The only issue will be trying to share the creds/url of the online mqtt broker to the sensor processor so it can relay sensor values.