## Description
Fully distributed locks that are globally synchronous, meaning at any snapshot in time no two clients think they hold the same lock.

## Participating Classes
* InterProcessMutex

## Usage
### Create an InterProcessMutex
<code><pre>
public InterProcessMutex(CuratorFramework client,
                         String path)
Parameters:
client - client
path - the path to lock
</pre></code>

### General Usage
To acquire the lock, use one of the acquire methods:
<code><pre>
public void acquire()
Acquire the mutex - blocking until it's available. Note: the same thread can call acquire 
re-entrantly. Each call to acquire must be balanced by a call to release()
</pre></code>
<code><pre>
public boolean acquire(long time,
                       TimeUnit unit)
Acquire the mutex - blocks until it's available or the given time expires. Note: the same thread can 
call acquire re-entrantly. Each call to acquire that returns true must be balanced by a call to release()
    &nbsp;
Parameters:
time - time to wait
unit - time unit
Returns:
true if the mutex was acquired, false if not
</pre></code>

To release the mutex, call:
<code><pre>
public void release()
Perform one release of the mutex if the calling thread is the same thread that acquired it. If the 
thread had made multiple calls to acquire, the mutex will still be held when this method returns.
</pre></code>

<b>NOTE:</b> A InterProcessMutex instance is reusable. i.e. don't create a new instance every time. Re-use a single instance.

## Error Handling
It is strongly recommended that you add a <code>ConnectionStateListener</code> and watch for SUSPENDED and LOST state changes. If a SUSPENDED state is reported you cannot be certain that you still hold the lock unless you subsequently receive a RECONNECTED state. If a LOST state is reported it is certain that you no longer hold the lock.
