## *IMPORTANT* - We recommend that you do NOT use ZooKeeper for Queues. Please see [[Tech Note 4]] for details.

## Description
An implementation of the Distributed Priority Queue ZK recipe.

## Participating Classes
* QueueBuilder
* QueueConsumer
* QueueSerializer
* DistributedPriorityQueue

## Usage
### Creating a DistributedPriorityQueue
<code><pre>
public static <T> QueueBuilder<T> builder(CuratorFramework client,
                                          QueueConsumer<T> consumer,
                                          QueueSerializer<T> serializer,
                                          java.lang.String queuePath)
Parameters:
client - the curator client
consumer - message consumer
serializer - serializer to use for items
queuePath - path to store queue
</pre></code>

<code><pre>
QueueBuilder&lt;MessageType>    builder = QueueBuilder.builder(client, consumer, serializer, path);
... more builder method calls as needed ...
DistributedPriorityQueue&lt;MessageType> queue = builder.buildPriorityQueue(minItemsBeforeRefresh);
</pre></code>

<code><pre>
public DistributedPriorityQueue&lt;T> buildPriorityQueue(int minItemsBeforeRefresh)
Build a DistributedPriorityQueue from the current builder values.

When the priority queue detects an item addition/removal, it will stop processing its current list of items and refresh the list. minItemsBeforeRefresh modifies this. It determines the minimum number of items from the active list that will get processed before a refresh.

Due to a quirk in the way ZooKeeper notifies changes, the queue will get an item addition/remove notification after every item is processed. This can lead to poor performance. Set minItemsBeforeRefresh to the value your application can tolerate being out of sync.

For example: if the queue sees 10 items to process, it will end up making 10 calls to ZooKeeper to check status. You can control this by setting minItemsBeforeRefresh to 10 (or more) and the queue will only refresh with ZooKeeper after 10 items are processed

Parameters:
minItemsBeforeRefresh - minimum items to process before refreshing the item list
</pre></code>

## General Usage
The queue must be started via the <code>start()</code> method. Call <code>close()</code> when you are done with the queue.

To add messages to the queue:
<code><pre>
queue.put(aMessage, priority);
</pre></code>

The consumer (<code>QueueConsumer.consumeMessage()</code>) will get called as messages arrive.

## Lock Safety
In the general usage case, the message is removed from the queue prior to the consumer being called. A more atomic mode is provided that removes the item from the queue only after the consumer successfully returns. To enable this mode, call the <code>lockPath()</code> method of the Queue Builder. This uses a lock to make the message recoverable. A lock is held while the message is being processed - this prevents other processes from taking the message. The message will not be removed from the queue until the consumer functor returns. Thus, if there is a failure or the process dies, the message will get sent to another process. There is a small performance penalty for this behavior however.

## Data Format
Same as [[Distributed Queue]]

## Error Handling
The <code>QueueConsumer</code> class extends <code>ConnectionStateListener</code>. When the queue is started, it adds the listener to the Curator instance. Users of the <code>DistributedPriorityQueue</code> must pay attention to any connection state changes.

If the SUSPENDED state is reported, the instance must assume that, until it receives a RECONNECTED state, the queue is no longer being updated. If the LOST state is reported, the queue is permanently down.