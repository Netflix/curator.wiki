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
