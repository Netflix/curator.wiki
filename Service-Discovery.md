## Packaging
Curator Service Discovery is in its own package in Maven Central: <code>curator-x-discovery</code>

## What Is a Service Discovery?
In SOA/distributed systems, services need to find each other. i.e. a web service might need to find a caching service, etc. DNS can be used for this but it is nowhere near flexible enough for services that are constantly changing. A Service Discovery system provides a mechanism for:

* Services to register their availability
* Locate a single instance of a particular service
* Notify when the instances of a service change

## Curator Service Discovery
A service instance is represented by the class: <code>ServiceInstance</code>. ServiceInstances have a name, id, address, port and/or ssl port, and an optional payload (user defined). ServiceInstances are serialized and stored in ZooKeeper in the following way:

<pre>
base path
       |_______ service A
                    |__________ instance 1 id --> (serialized ServiceInstance)
                    |__________ instance 2 id --> (serialized ServiceInstance)
                    |__________ ...
       |_______ service B
                    |__________ instance 1 id --> (serialized ServiceInstance)
                    |__________ instance 2 id --> (serialized ServiceInstance)
                    |__________ ...
</pre>

MORE TBD