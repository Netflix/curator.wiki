== IMPORTANT NOTE ==
The Curator Client is a low-level API. It is strongly recommended that you use the Curator [[Framework]] instead of directly using CuratorZookeeperClient.

== Background ==
CuratorZookeeperClient is a wrapper around ZooKeeper's Java client that makes client access to ZooKeeper much simpler and less error prone. It provides the following features:<br/>
* Continuous connection management - ZooKeeper has many caveats regarding connection management (see the ZooKeeper FAQ for details). ZookeeperClient takes care of most of them automatically.
* Operation retry utilities - a method for retrying operations is provided
* Test ZooKeeper server - an in-process, self-contained ZooKeeper test server is provided that can be used for test cases and experimentation

== Method Documentation ==
{|
! Method
! Description
|-
|''Constructor''
| Create a connection to a given ZooKeeper cluster. You can pass in an optional watcher. You must provide a [[#Retry Policy]]
|-
|getZooKeeper()
|Returns the managed ZooKeeper instance. '''IMPORTANT NOTES:'''<br/>
* It takes time for a connection to complete, you should validate that the connection is complete before using other methods
* The managed ZooKeeper instance can change due to certain events. Do not hold on to the instance for long periods. Always get a fresh reference from getZooKeeper()
|-
|isConnected()
|Returns true if the ZooKeeper client is currently connected (this can always changed due to errors)
|-
|blockUntilConnectedOrTimedOut()
|A convenience method that blocks until the initial connection is successful or times out
|-
|close()
|Close the connection
|-
|setRetryPolicy()
|Change the retry policy
|-
|newRetryLoop()
|Allocate a new [[#Retry Loop]] - see details below
|}
