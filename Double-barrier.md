## Description
An implementation of the Distributed Double Barrier ZK recipe.

Double barriers enable clients to synchronize the beginning and the end of a computation. When enough processes have joined the barrier, processes start their computation and leave the barrier once they have finished.

## Participating Classes
* DistributedDoubleBarrier

## Usage
### Creating a DistributedBarrier
<code><pre>
public DistributedDoubleBarrier(CuratorFramework client,
                                String barrierPath,
                                int memberQty)
Creates the barrier abstraction. memberQty is the number of members in the barrier. When enter() is called, it blocks until all members have entered. When leave() is called, it blocks until all members have left.
Parameters:
client - the client
barrierPath - path to use
memberQty - the number of members in the barrier
</pre></code>

## General Usage
To enter on the barrier:
<code><pre>
public void     enter();
</pre></code>

To leave on the barrier:
<code><pre>
public void     leave();
</pre></code>

## Error Handling
DistributedDoubleBarrier instances watch for connection loss and will throw an exception from <code>enter()</code> and/or <code>leave()</code>.