#Picking the tools for HA

This page contains my thought process in picking a tool for setting up highly available notification processors.

The main contenders in my mind at the time of writing this wiki is ETCD, Consul & Serf.

###Serf

[Serf](https://www.serfdom.io/intro/index.html) is a tool built by HashiCorp to solve some distributed system problems.

* Cluster Membership
* Failure Detection at node level
  * Will let you know if the VM is down but not necessarily if the service is not running. Technically it only checks to see if the Serf agent is running.
* Lightweight 
  * 5-10MB of memory
* UDP Messages
* Eventually Consistent
  * more highly available that strongly consistent systems
  * possible return of outdated values
  * every read will succeed
* AP system
  * Will continue to function in most circumstances

###Consul

* Health Checking
  * It can be used at a service level rather than the node level. That is, is the notification processor running on the VM.
  * It is flexible and robust.
* Key/Value Store
  * Can be used for leader election
* Service Discovery
  * It could be used to _provide_ a service like MQTT thus allowing the sensor and notification processors to _discover_ it.


###ETCD

* Agentless
* Leader election
* Distributed Locking
* Currently familiar
  * Since I'm using it at work

## Other Thoughts

At the time of writing this, the notification processors hold state, unfortunately. The NP needs to know when was the last time it sent a notification event for a particular sensor as part of its rate limiting feature.