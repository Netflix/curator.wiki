== Leader Election  == <br/>

See: '''[[Leader Election|Leader Election Details]]''' <br/>

Per Wikipedia: 
<blockquote>In distributed computing, leader election is the process of designating a single process as the organizer of some task distributed among several computers (nodes). Before the task is begun, all network nodes are unaware which node will serve as the "leader," or coordinator, of the task. After a leader election algorithm has been run, however, each node throughout the network recognizes a particular, unique node as the task leader.</blockquote>

Leader Election in the Curator [[Framework]] is provided by the <code>LeaderSelector</code> class. A specified path in ZooKeeper is specified to hold the leadership state. Any other process (or thread) can join in by using the same path. When a leader is selected, it is notified via a LeaderSelectorListener that is passed to the LeaderSelector constructor.

''Usage'' <br/>
Allocate a LeaderSelector passing in the CuratorFramework instance, the ZNode path and a listener and then call start(). When done, call close(). In the background, leadership elections will take place. If your instance is selected as leader, the takeLeadership() method of your listener will get called. takeLeadership() should not return until you are done with leadership - i.e. when takeLeadership() returns, your leadership is resigned and another leader will be elected.

== Shared Lock ==<br/>

See: '''[[Shared Lock|Shared Lock Details]]''' <br/>

<blockquote>Fully distributed locks that are globally synchronous, meaning at any snapshot in time no two clients think they hold the same lock.</blockquote>

Shared locks in the Curator [[Framework]] are provided by the <code>InterProcessMutex</code> class. Locks are held on a specified path in ZooKeeper. Any other process that locks on the same path will get the mutex behavior.

''Usage''<br/>
Allocate an InterProcessMutex passing in the CuratorFramework instance and the ZNode path. To acquire the lock, call one of the acquire() methods. Once you have the lock, do your work and finally release the lock by calling release(). Note: InterProcessMutex instances are re-entrant.

== Shared Semaphore ==<br/>

See: '''[[Shared Semaphore|Shared Semaphore Details]]''' <br/>

<blockquote>A counting semaphore that works across JVMs. All processes in all JVMs that use the same lock path will achieve an inter-process limited set of leases. Further, this semaphore is mostly "fair" - each user will get a lease in the order requested (from ZK's point of view).</blockquote>

Shared sempahores in the Curator [[Framework]] are provided by the <code>InterProcessSemaphore</code> class. Locks are held on a specified path in ZooKeeper. All processes in all JVMs that use the same lock path will achieve an inter-process limited set of leases.

''Usage''<br/>
Allocate an InterProcessSemaphore passing in the CuratorFramework instance and a ZNode path. There are two modes for determining the max leases for the semaphore. In the first mode the max leases is a convention maintained by the users of a given path. In the second mode a [[Shared Counter]] is used as the method for semaphores of a given path to determine the max leases.

Use one of the <code>acquire()</code> methods to get a <code>Lease</code> object that represents acquired leases. Close the lease when it is no longer needed. If the client session drops (crash, etc.), any leases held by the client are automatically closed and made available to other clients.

== Multi-Shared Lock ==<br/>

See: '''[[Multi Shared Lock|Multi-Shared Lock Details]]''' <br/>

<blockquote>A container that manages multiple locks as a single entity. When acquire() is called, all the locks are acquired. If that fails, any paths that were acquired are released. Similarly, when release() is called, all locks are released (failures are ignored).</blockquote>

''Usage''<br/>
Allocate an InterProcessMultiLock passing in the CuratorFramework instance and either a list of paths or a list of locks. When <code>acquire</code> is called, each lock is acquired in order. If any fail, the subset that has been acquired is released. When <code>release</code> is called, all the locks are released in the reverse order that they were locked.

== Distributed Queue ==<br/>

See: '''[[Distributed Queue|Distributed Queue Details]]''' <br/>

<blockquote>An implementation of the Distributed Queue ZK recipe. Items put into the queue are guaranteed to be ordered (by means of ZK's PERSISTENT_SEQUENTIAL node). If a single consumer takes items out of the queue, they will be ordered FIFO. If ordering is important, use a LeaderSelector to nominate a single consumer.</blockquote>

Distributed Queues in the Curator [[Framework]] are provided by the <code>DistributedQueue</code> class. A specified path in ZooKeeper is used to hold the queued items. Any number of clients can add to and/or take items from the queue.

''Usage''<br/>
Allocate a DistributedQueue passing in the CuratorFramework instance, a message consumer, a serializer (converts data to/from bytes) and the ZNode path to use for the queue and then call start(). When done, call close(). 

== Distributed Priority Queue ==<br/>

See: '''[[Distributed Priority Queue|Distributed Priority Queue Details]]''' <br/>

<blockquote>An implementation of the Distributed Priority Queue ZK recipe.</blockquote>

Distributed Queues in the Curator [[Framework]] are provided by the <code>DistributedPriorityQueue</code> class. Internally, it uses a DistributedQueue. The only difference is that you specify a priority when putting into the queue.

''Usage''<br/>
Allocate a DistributedPriorityQueue passing in the CuratorFramework instance, a message consumer, a serializer (converts data to/from bytes) and the ZNode path to use for the queue and then call start(). When done, call close().

== Barrier ==<br/>

See: '''[[Barrier|Barrier Details]]''' <br/>

<blockquote>Distributed systems use barriers to block processing of a set of nodes until a condition is met at which time all the nodes are allowed to proceed.</blockquote>

''Usage'' <br/>
Allocate a DistributedBarrier passing in the CuratorFramework instance and a path for the barrier. Then, call <code>waitOnBarrier()</code>.

== Double Barrier ==<br/>

See: '''[[Double Barrier|Double Barrier Details]]''' <br/>

<blockquote>Double barriers enable clients to synchronize the beginning and the end of a computation. When enough processes have joined the barrier, processes start their computation and leave the barrier once they have finished.</blockquote>

''Usage'' <br/>
Allocate a DistributedDoubleBarrier passing in the CuratorFramework instance, a path for the barrier and the number of members participating. Call <code>enter()</code> to enter the barrier and <code>leave()</code> to leave the barrier.

== Shared Counter ==<br/>

See: '''[[Shared Counter|Shared Counter Details]]''' <br/>

<blockquote>Manages a shared integer. All clients watching the same path will have the up-to-date value of the shared integer (considering ZK's normal consistency guarantees).</blockquote>

''Usage'' <br/>
Allocate a SharedCount passing in the CuratorFramework instance and a path for the counter. You can also set a listener to get notified of changes to the counter.

== Distributed Atomic Long ==<br/>

See: '''[[Distributed Atomic Long|Distributed Atomic Long Details]]''' <br/>

<blockquote>A counter that attempts atomic increments. It first tries using optimistic locking. If that fails, an optional InterProcessMutex is taken. For both optimistic and mutex, a retry policy is used to retry the increment</blockquote>

''Usage'' <br/>
Allocate a DistributedAtomicLong passing in the CuratorFramework instance, a path for the counter a retry policy and optional mutex promotion arguments. Then call the various increment methods as needed.
