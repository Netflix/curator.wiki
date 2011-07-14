## What Is It?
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