## What Is **Curator**?
The Zookeeper ClientFramework is a high-level API that greatly simplifies using ZooKeeper. It adds many features that build on ZooKeeper and handles the complexity of managing connections to the ZooKeeper cluster and retrying operations. Some of the features are:

### Automatic connection management:
* There are potential error cases that require ZooKeeper clients to recreate a connection and/or retry operations (documented here). The ClientFramework automatically and transparently (mostly) handles these cases.

### Cleaner API:
* The ClientFramework simplifies the raw ZooKeeper methods, events, etc.
* ClientFramework provides a modern, fluent interface

### Recipe implementations (see ZooKeeper Recipes):
* Leader election
* Shared lock
* Path cache and watcher
* Many more...

### Allocating a ClientFramework Instance
ClientFramework are allocated using the ClientFrameworkFactory which provides both factory methods and a builder for creating instances. IMPORTANT: ClientFramework instances are fully thread-safe. You should share one ClientFramework per ZooKeeper cluster in your application.

The factory methods (newClient()) provide a simplified way of creating an instance. The Builder gives control over all parameters. Once you have a ClientFramework instance, you must call the start() method. At the end of your application, you should call close().

### ClientFramework API
The ClientFramework uses a Fluent-style interface. Operations are constructed using builders returned by the ClientFramework instance. When strung together, the methods form sentence-like statements. e.g.  
`client.create().forPath("/head", new byte[0]); `  
`client.delete().inBackground().forPath("/head");`  
`client.create().withMode(CreateMode.EPHEMERAL_SEQUENTIAL).forPath("/head/child", new byte[0]);`  
`client.getData().watched().inBackground().forPath("/test");`  

### Methods:
* create() - Begins a create operation. Call additional methods (mode or background) and finalize the operation by calling forPath()
* delete() - Begins a delete operation. Call additional methods (version or background) and finalize the operation by calling forPath()
* checkExists() - Begins an operation to check that a ZNode exists. Call additional methods (watch or background) and finalize the operation by calling forPath()
* getData() - Begins an operation to get a ZNode's data. Call additional methods (watch, background or get stat) and finalize the operation by calling forPath()
* setData() - Begins an operation to set a ZNode's data. Call additional methods (version or background) and finalize the operation by calling forPath()
* getChildren() - Begins an operation to get a ZNode's list of children ZNodes. Call additional methods (watch, background or get stat) and finalize the operation by calling forPath()
