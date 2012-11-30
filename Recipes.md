Curator implements all of the recipes listed on the ZooKeeper recipes doc (except two phase commit). Click on the recipe name below for detailed documentation.

<table>

<tr><td colspan="2"><b>Elections</b></td></tr>

<tr>
<td nowrap>[[Leader Latch]]</td>
<td>
In distributed computing, leader election is the process of designating a single process as the organizer of some task distributed among several computers (nodes). Before the task is begun, all network nodes are unaware which node will serve as the "leader," or coordinator, of the task. After a leader election algorithm has been run, however, each node throughout the network recognizes a particular, unique node as the task leader.
</td>
</tr>

<tr>
<td nowrap>[[Leader Election]]</td>
<td>
Initial Curator leader election recipe.
</td>
</tr>

<tr><td colspan="2"></td></tr>
<tr><td colspan="2"></td></tr>

<tr><td colspan="2"><b>Locks</b></td></tr>

<tr>
<td nowrap>[[Shared Reentrant Lock]]</td>
<td>
Fully distributed locks that are globally synchronous, meaning at any snapshot in time no two clients think they hold the same lock.
</td>
</tr>

<tr>
<td nowrap>[[Shared Lock]]</td>
<td>
Similar to [[Shared Reentrant Lock]] but not reentrant.
</td>
</tr>

<tr>
<td nowrap>[[Shared Reentrant Read Write Lock]]</td>
<td>
A re-entrant read/write mutex that works across JVMs. A read write lock maintains a pair of associated locks, one for read-only operations and one for writing. The read lock may be held simultaneously by multiple reader processes, so long as there are no writers. The write lock is exclusive.
</td>
</tr>

<tr>
<td nowrap>[[Shared Semaphore]]</td>
<td>
A counting semaphore that works across JVMs. All processes in all JVMs that use the same lock path will achieve an inter-process limited set of leases. Further, this semaphore is mostly "fair" - each user will get a lease in the order requested (from ZK's point of view).
</td>
</tr>

<tr>
<td nowrap>[[Multi Shared Lock]]</td>
<td>
A container that manages multiple locks as a single entity. When acquire() is called, all the locks are acquired. If that fails, any paths that were acquired are released. Similarly, when release() is called, all locks are released (failures are ignored).
</td>
</tr>

<tr><td colspan="2"></td></tr>
<tr><td colspan="2"><b>Queues</b></td></tr>

<tr>
<td nowrap>[[Distributed Queue]]</td>
<td>
An implementation of the Distributed Queue ZK recipe. Items put into the queue are guaranteed to be ordered (by means of ZK's PERSISTENT_SEQUENTIAL node). If a single consumer takes items out of the queue, they will be ordered FIFO. If ordering is important, use a LeaderSelector to nominate a single consumer.
</td>
</tr>

<tr>
<td nowrap>[[Distributed Id Queue]]</td>
<td>
A version of DistributedQueue that allows IDs to be associated with queue items. Items can then be removed from the queue if needed.
</td>
</tr>

<tr>
<td nowrap>[[Distributed Priority Queue]]</td>
<td>
An implementation of the Distributed Priority Queue ZK recipe.
</td>
</tr>

<tr>
<td nowrap>[[Distributed Delay Queue]]</td>
<td>
An implementation of a Distributed Delay Queue.
</td>
</tr>

<tr>
<td nowrap>[[Simple Distributed Queue]]</td>
<td>
A drop-in replacement for the DistributedQueue that comes with the ZK distribution.
</td>
</tr>

<tr><td colspan="2"></td></tr>
<tr><td colspan="2"><b>Barriers</b></td></tr>

<tr>
<td nowrap>[[Barrier]]</td>
<td>
Distributed systems use barriers to block processing of a set of nodes until a condition is met at which time all the nodes are allowed to proceed.
</td>
</tr>

<tr>
<td nowrap>[[Double Barrier]]</td>
<td>
Double barriers enable clients to synchronize the beginning and the end of a computation. When enough processes have joined the barrier, processes start their computation and leave the barrier once they have finished.
</td>
</tr>

<tr><td colspan="2"></td></tr>
<tr><td colspan="2"><b>Counters</b></td></tr>

<tr>
<td nowrap>[[Shared Counter]]</td>
<td>
Manages a shared integer. All clients watching the same path will have the up-to-date value of the shared integer (considering ZK's normal consistency guarantees).
</td>
</tr>

<tr>
<td nowrap>[[Distributed Atomic Long]]</td>
<td>
A counter that attempts atomic increments. It first tries using optimistic locking. If that fails, an optional InterProcessMutex is taken. For both optimistic and mutex, a retry policy is used to retry the increment.
</td>
</tr>

<tr><td colspan="2"></td></tr>

<tr><td colspan="2"><b>Caches</b></td></tr>

<tr>
<td nowrap>[[Path Cache]]</td>
<td>
A Path Cache is used to watch a ZNode. Whenever a child is added, updated or removed, the Path Cache will change its state to contain the current set of children, the children's data and the children's state.
Path caches in the Curator Framework are provided by the PathChildrenCache class. Changes to the path are passed to registered PathChildrenCacheListener instances.
</td>
</tr>

<tr>
<td nowrap>[[Node Cache]]</td>
<td>
A utility that attempts to keep the data from a node locally cached. This class will watch the node, respond to update/create/delete events, pull down the data, etc. You can register a listener that will get notified when changes occur.
</td>
</tr>

<tr><td colspan="2"></td></tr>

</table>