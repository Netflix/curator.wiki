## Path Cache

See: <b>[[Path Cache]]</b>

<blockquote>A Path Cache is used to watch a ZNode. Whenever a child is added, updated or removed, the Path Cache will change its state to contain the current set of children, the children's data and the children's state.</blockquote>

Path caches in the Curator [[Framework]] are provided by the <code>PathChildrenCache</code> class. Changes to the path are passed to registered PathChildrenCacheListener instances.

<i>Usage</i><br/>
Allocate a PathChildrenCache passing in the CuratorFramework instance and the ZNode path to watch. Register one or more listeners (optional) via the addListener() method. Call start() to begin watching. Call close() when done with the cache. At any time, call getCurrentData() to get the current list of children and their data and states. Whenever the state of the path changes, listeners are notified via their childEvent() methods, receiving a PathChildrenCacheEvent object.

<b>IMPORTANT:</b> it's not possible for the cache to be absolutely consistent/coherent with the ZooKeeper cluster. Always use version numbers when mutating state.

## Test Server
In the utils package of the [[Client]] code, the <code>TestingServer</code> class is provided. This class creates a local, in-process ZooKeeper server that can be used for testing.

## Test Cluster
In the utils package of the [[Client]] code, the <code>TestingCluster</code> class is provided. This class creates an internally running ensemble of ZooKeeper servers.

## ZKPaths
Various static methods to help with using ZooKeeper ZNode paths:

* getNodeFromPath: Given a full path, return the node name. i.e. "/one/two/three" will return "three"
* mkdirs: Make sure all the nodes in the path are created.
* getSortedChildren: Return the children of the given path sorted by sequence number
* makePath: Given a parent path and a child node, create a combined full path

## EnsurePath
Utility to ensure that a particular path is created.
The first time it is used, a synchronized call to <code>ZKPaths.mkdirs(ZooKeeper, String)</code> is made to ensure that the entire path has been created (with an empty byte array if needed). Subsequent calls with the instance are un-synchronized NOPs.

Usage: 
<code><pre>
EnsurePath       ensurePath = new EnsurePath(aFullPathToEnsure);
...
String           nodePath = aFullPathToEnsure + "/foo";
ensurePath.ensure(zk);   // first time syncs and creates if needed
zk.create(nodePath, ...);
...
ensurePath.ensure(zk);   // subsequent times are NOPs
zk.create(nodePath, ...);
</pre></code>

*NOTE:* There's a method in the [[CuratorFramework class|Framework]] that returns an EnsurePath instance that is namespace aware.

## BlockingQueueConsumer

See: <b>[[DistributedQueue|Distributed-Queue]]</b> and <b>[[DistributedPriorityQueue|Distributed-Priority-Queue]]</b>

A queue consumer that provides behavior similar to a the JDK's BlockingQueue. 
