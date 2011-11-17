## Background
ZooKeeper is a very low level system that requires users to do a lot of housekeeping. See:

* http://wiki.apache.org/hadoop/ZooKeeper/FAQ

The Curator [[Framework]] is designed to hide as much of the details/tedium of this housekeeping. 

## Connection Guarantees
The Curator [[Framework]] constantly monitors the connection to the ZooKeeper ensemble. Further every operation is wrapped in a retry mechanism. Thus, the following guarantees can be made:

* Every Curator operation properly waits until the ZooKeeper connection is established
* Every Curator [[Framework]] operation (create, getData, etc.) is guaranteed to manage connection loss and/or session expiration per the currently set retry policy
* If the connection is temporarily lost, Curator will attempt to retry the operation until it succeeds per the currently set retry policy

## Notifications

...MORE TBD...