## Packaging
Curator Service Discovery is in its own package in Maven Central: <code>curator-x-discovery</code>

## What Is a Discovery Service?
In SOA/distributed systems, services need to find each other. i.e. a web service might need to find a caching service, etc. DNS can be used for this but it is nowhere near flexible enough for services that are constantly changing. A Service Discovery system provides a mechanism for:

* Services to register their availability
* Locating a single instance of a particular service
* Notifying when the instances of a service change

## Curator Service Discovery
### ServiceInstance
A service instance is represented by the class: <code>ServiceInstance</code>. ServiceInstances have a name, id, address, port and/or ssl port, and an optional payload (user defined). ServiceInstances are serialized and stored in ZooKeeper in the following way:

<pre>
base path
       |_______ service A name
                    |__________ instance 1 id --> (serialized ServiceInstance)
                    |__________ instance 2 id --> (serialized ServiceInstance)
                    |__________ ...
       |_______ service B name
                    |__________ instance 1 id --> (serialized ServiceInstance)
                    |__________ instance 2 id --> (serialized ServiceInstance)
                    |__________ ...
       |_______ ...
</pre>

### ServiceProvider
The main abstraction class is <code>ServiceProvider</code>. It encapsulates the discovery service for a particular named service along with a provider strategy. A provider strategy is a scheme for selecting one instance from a set of instances for a given service. There are three bundled strategies: Round Robin, Random and Sticky (always selects the same one).

ServiceProviders are allocated by using a <code>ServiceProviderBuilder</code>. You obtain a ServiceProviderBuilder from the ServiceDiscovery (see below). The ServiceProviderBuilder allows you to set the service name and several other optional values. 

The ServiceProvider must be started by calling <code>start()</code>. When finished you should call <code>close()</code>. The only method in ServiceProvider is:

<code><pre>
public ServiceInstance&lt;T> getInstance()
                            throws Exception
Return an instance for a single use. IMPORTANT: users should not hold on to the instance 
returned. A fresh instance should always be retrieved.
Returns:
the instance to use
</pre></code>

### ServiceDiscovery
In order to allocate a ServiceProvider, you must have a ServiceDiscovery. There are two constructors:

<code><pre>
public ServiceDiscovery(CuratorFramework client,
                        String basePath,
                        InstanceSerializer&lt;T> serializer)
Parameters:
client - the client
basePath - base path to store data
serializer - serializer for instances (e.g. JsonInstanceSerializer)
</pre></code>

<code><pre>
public ServiceDiscovery(CuratorFramework client,
                        String basePath,
                        InstanceSerializer&lt;T> serializer,
                        ServiceInstance&lt;T> thisInstance)
Parameters:
client - the client
basePath - base path to store data
serializer - serializer for instances (e.g. JsonInstanceSerializer)
thisInstance - instance that represents the service that is running. The instance will get auto-registered
</pre></code>

You must call <code>start()</code> on the object and, when done with it, call <code>close()</code>.

### Low Level APIs

The ServiceProvider API is all you should need for most purposes. However, for finer grained control, you can use these methods:

*Registering/Unregistering Services*

Normally, you pass your application's service descriptor to the ServiceDiscovery constructor and it will get registered/unregistered automatically. If, though, you need to manually do this, use these methods:

<code><pre>
public void registerService(ServiceInstance&lt;T> service)
                    throws Exception
Register/re-register/update a service instance
Parameters:
service - service to add
</pre></code>

<code><pre>
public void unregisterService(ServiceInstance&lt;T> service)
                      throws Exception
Unregister/remove a service instance
Parameters:
service - the service
</pre></code>

*Querying for Services*

You can query for all service names, all instances of a particular service, or single service instance.

<code><pre>
public Collection&lt;String> queryForNames()
                              throws Exception
Return the names of all known services
Returns:
list of service names
</pre></code>

<code><pre>
public Collection&lt;ServiceInstance&lt;T>> queryForInstances(String name)
                                            throws Exception
Return all known instances for the given service
Parameters:
name - name of the service
Returns:
list of instances (or an empty list)
</pre></code>

<code><pre>
public ServiceInstance&lt;T> queryForInstance(String name,
                                         String id)
                                 throws Exception
Return a service instance POJO
Parameters:
name - name of the service
id - ID of the instance
Returns:
the instance or null if not found
</pre></code>

*Service Cache*

Each of the above query methods calls ZooKeeper directly. If you need more than occasional querying of services you can use the <code>ServiceCache</code>. It caches in memory the list of instances for a particular service. It uses a Watcher to keep the list up to date.

You allocate a ServiceCache via the builder returned by <code>ServiceDiscovery.serviceCacheBuilder()</code>. The ServiceCache object must be started by calling <code>start()</code> and, when done, you should call <code>close()</code>. You can get the currently known list of instances for the service by calling:

<code><pre>
public Collection&lt;ServiceInstance&lt;T>> getInstances()
Return the current list of instances. NOTE: there is no guarantee of freshness. This is merely 
the last known list of instances. However, the list is updated via a ZooKeeper watcher so it 
should be fresh within a window of a second or two.
</pre></code>

ServiceCache supports a listener that gets notified when Watcher has updated the list of instances:

<code><pre>
/**
 * Listener for changes to a service cache
 */
public interface ServiceCacheListener extends ConnectionStateListener
{
    /**
     * Called when the cache has changed (instances added/deleted, etc.)
     */
    public void cacheChanged();
}
</pre></code>
