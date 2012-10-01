## *IMPORTANT* - We recommend that you do NOT use ZooKeeper for Queues. Please see [[Tech Note 4]] for details.

## Description
This is an alternate version of [[Distributed Queue]] that supports assigning IDs to the items added to the queue. Items put into the queue are guaranteed to be ordered (by means of ZK's PERSISTENT_SEQUENTIAL node). If a single consumer takes items out of the queue, they will be ordered FIFO. If ordering is important, use a LeaderSelector to nominate a single consumer.

## Participating Classes
* QueueBuilder
* QueueConsumer
* QueueSerializer
* DistributedQueue

## Usage
### Creating a DistributedIdQueue
See [[Distributed Queue]] for details of using the builder, the only difference is to use the <code>buildIdQueue()</code> method.

## General Usage
The queue must be started via the <code>start()</code> method. Call <code>close()</code> when you are done with the queue.

To add messages to the queue:
<code><pre>
queue.put(aMessage, messageId);
</pre></code>

To remove messages from the queue:
<code><pre>
int numberRemoved = queue.remove(messageId);
</pre></code>


Your consumer (<code>QueueConsumer.consumeMessage()</code>) will get called as messages arrive.

The lock safety and error handling are the same as for [[Distributed Queue]].