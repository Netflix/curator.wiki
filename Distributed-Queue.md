## *IMPORTANT* - We recommend that you do NOT use ZooKeeper for Queues. Please see [[Tech Note 4]] for details.

## Description
An implementation of the Distributed Queue ZK recipe. Items put into the queue are guaranteed to be ordered (by means of ZK's PERSISTENT_SEQUENTIAL node). If a single consumer takes items out of the queue, they will be ordered FIFO. If ordering is important, use a LeaderSelector to nominate a single consumer.

## Participating Classes
* QueueBuilder
* QueueConsumer
* QueueSerializer
* DistributedQueue

## Usage
### Creating a DistributedQueue
<code><pre>
public static <T> QueueBuilder<T> builder(CuratorFramework client,
                                          QueueConsumer<T> consumer,
                                          QueueSerializer<T> serializer,
                                          java.lang.String queuePath)
Parameters:
client - the curator client
consumer - functor to receive messages
serializer - serializer to use for items
queuePath - path to store queue
</pre></code>

<code><pre>
QueueBuilder<MessageType>    builder = QueueBuilder.builder(client, consumer, serializer, path);
... more builder method calls as needed ...
DistributedQueue<MessageType queue = builder.build();
</pre></code>

## General Usage
The queue must be started via the <code>start()</code> method. Call <code>close()</code> when you are done with the queue.

To add messages to the queue:
<code><pre>
queue.put(aMessage);
</pre></code>

Your consumer (<code>QueueConsumer.consumeMessage()</code>) will get called as messages arrive.

## Lock Safety
In the general usage case, the message is removed from the queue prior to the consumer being called. A more atomic mode is provided that removes the item from the queue only after the consumer successfully returns. To enable this mode, call the <code>lockPath()</code> method of the Queue Builder. This uses a lock to make the message recoverable. A lock is held while the message is being processed - this prevents other processes from taking the message. The message will not be removed from the queue until the consumer functor returns. Thus, if there is a failure or the process dies, the message will get sent to another process. There is a small performance penalty for this behavior however.

## Data Format
The Distributed queue writes messages using this format:

<table>
<tr>
<td>OFFSET</td><td>SIZE</td><td>DESCRIPTION</td>
</tr>
<tr>
<td>0</td><td>4</td><td>Format version. Currently 0x00010001</td>
</tr>
<tr>
<td>4</td><td>1</td><td>Opcode: 0x01 = message, 0x02 = End of data</td>
</tr>
<tr>
<td>5</td><td>4</td><td>Message byte length</td>
</tr>
<tr>
<td>9</td><td>n</td><td>Message: serialized message bytes</td>
</tr>
<tr>
<td>9 + n</td><td>...</td><td>Next set of opcode-size-bytes until end of data</td>
</tr>
</table>

## Error Handling
The <code>QueueConsumer</code> class extends <code>ConnectionStateListener</code>. When the queue is started, it adds the listener to the Curator instance. Users of the <code>DistributedQueue</code> must pay attention to any connection state changes.

If the SUSPENDED state is reported, the instance must assume that, until it receives a RECONNECTED state, the queue is no longer being updated. If the LOST state is reported, the queue is permanently down.