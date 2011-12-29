## Packaging
Curator Service Discovery is in its own package in Maven Central: <code>curator-x-discovery-server</code>

## Description
The Service Discovery Server bridges non-Java or legacy applications with the Curator [[Service Discovery]]. It exposes RESTful web services to register, remove, query, etc. services.

The Service Discovery Server provides JAX-RS components that can be incorporated into a container of your choice (Tomcat, Jetty, etc.). You can also choose any JAX-RS provider (Jersey, RESTEasy, etc.). 

## Deploying the Server
The server must be combined with a JAX-RS implementation (Jersey, etc.) and a container (Tomcat, Jetty, etc.). 

Several singletons need to be injected:

* ServiceDiscovery
* DiscoveryContext
* JsonServiceInstanceMarshaller
* JsonServiceInstancesMarshaller
* JsonServiceNamesMarshaller

Additionally the JAX-RS Resource class must be injected. Due to how most JAX-RS implementations are written, you must create a concrete class that extends this using your payload type. The concrete class should have the base path that you'd like to use.
Because the JAX-RS implementation can create a new instance of the resource for every request, your concrete class must use a context resolver to access the DiscoveryContext. Or, if you are using an IoC framework, you can access it that way.

Here's a version that has no payload (i.e. a Void payload):
<code><pre>
   @Path("/")
   public class MyResource extends DiscoveryResource&lt;Void> {
       public MyResource(@Context ContextResolver&lt;DiscoveryContext&lt;Void>> resolver) {
           // note: this may not work with all JAX-RS implementations
           super(resolver.getContext(DiscoveryContext.class));
       }
   }
</pre></code>   

## REST
Clients must make appropriate REST calls to register themselves and send periodic heartbeats. They can also find services via REST calls:

### putService
<b>Method:</b> PUT<br/>
<b>Path:</b> v1/service/{name}/{id}<br/>
<b>Request Entity:</b> ServiceInstance<br/>
<b>Response Entity:</b> n/a<br/>
<b>Description:</b> {name} is the service name, {id} is the instance id. The request entity is a _ServiceInstance_. This method registers a service instance. If the ServiceType is STATIC, the instance is registered only for the pre-defined period (defined in the DiscoveryContext). STATIC services must call putService at least once per period. PERMANENT services are registered until they are manually deleted.

### removeService
<b>Method:</b> DELETE<br/>
<b>Path:</b> v1/service/{name}/{id}<br/>
<b>Request Entity:</b> n/a<br/>
<b>Response Entity:</b> n/a<br/>
<b>Description:</b> {name} is the service name, {id} is the instance id. The specified service is deleted/unregistered.

### get
<b>Method:</b> GET<br/>
<b>Path:</b> v1/service/{name}/{id}<br/>
<b>Request Entity:</b> n/a<br/>
<b>Response Entity:</b> ServiceInstance<br/>
<b>Description:</b> {name} is the service name, {id} is the instance id. Returns the complete _ServiceInstance_ for the specified service. 404 is returned if not found.

### getAllNames
<b>Method:</b> GET<br/>
<b>Path:</b> v1/service<br/>
<b>Request Entity:</b> n/a<br/>
<b>Response Entity:</b> ServiceNames<br/>
<b>Description:</b> Returns all currently registered service names.

### getAll
<b>Method:</b> GET<br/>
<b>Path:</b> v1/service/{name}<br/>
<b>Request Entity:</b> n/a<br/>
<b>Response Entity:</b> ServiceInstances<br/>
<b>Description:</b> {name} is the service name. Returns all service instances for the named service.

### getAny
<b>Method:</b> GET<br/>
<b>Path:</b> v1/anyservice/{name}<br/>
<b>Request Entity:</b> n/a<br/>
<b>Response Entity:</b> ServiceInstance<br/>
<b>Description:</b> {name} is the service name. Return a random instance from the given service or 404.

## JSON specs
The JSON specifications for the REST entities are documented here: https://github.com/Netflix/curator/tree/master/curator-x-discovery-server