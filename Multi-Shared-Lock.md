## Description
A container that manages multiple locks as a single entity. When acquire() is called, all the locks are acquired. If that fails, any paths that were acquired are released. Similarly, when release() is called, all locks are released (failures are ignored).

## Participating Classes
* InterProcessMultiLock
* InterProcessLock

## Usage
### Creating a InterProcessMultiLock
<code><pre>
public InterProcessMultiLock(List&lt;InterProcessLock> locks)
Creates a multi lock of any type of inter process lock
Parameters:
locks - the locks
</pre></code>

<code><pre>
public InterProcessMultiLock(CuratorFramework client,
                             List&lt;String> paths)
Creates a multi lock of InterProcessMutexes
Parameters:
client - client
paths - list of paths to manage in the order that they are to be locked
</pre></code>

## General Usage
The usage is the same as for [[Shared Lock]]. However, When acquire() is called, all the locks are acquired. If that fails, any paths that were acquired are released. Similarly, when release() is called, all locks are released (failures are ignored).