## Description
An implementation of the Distributed Barrier ZK recipe.

## Participating Classes
* DistributedBarrier

## Usage
### Creating a DistributedBarrier
<code><pre>
public DistributedBarrier(CuratorFramework client,
                          String barrierPath)
Parameters:
client - client
barrierPath - path to use as the barrier
</pre></code>

## General Usage
To wait on the barrier:
<code><pre>
public void waitOnBarrier()
</pre></code>

There are utilities for setting/removing the barrier:

<code><pre>
setBarrier();
removeBarrier();
</pre></code>

## Error Handling
DistributedBarrier instances watch for connection loss and will throw an exception from <code>waitOnBarrier()</code>.