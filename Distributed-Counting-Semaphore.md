## Description
A traditional-style counting semaphore that is distributed. Essentially, this is a lock on a shared counter. When the counter is greater than 0, calls to acquire() succeed. When the counter is 0, calls to acquire() block until release() is called.

## Participating Classes
* CountingInterProcessSemaphore

## Usage
### Creating an InterProcessSemaphore
<code><pre>
public CountingInterProcessSemaphore(CuratorFramework client,
                                     String lockPath)
Parameters:
client - client
lockPath - ZK path to use for locking and holding the count
</pre></code>

## General Usage
To acquire one lease/usage, use one of the acquire methods:
<code><pre>
public void acquire()
    &nbsp;
Acquire 1 lease, reducing the number of available leases by 1. If there are 
no leases currently available, this method blocks until another thread/process 
calls release().

<code><pre>
public void acquire(int qty)
    &nbsp;
Acquire qty leases, reducing the number of available leases by qty. If there 
are not enough leases currently available, this method blocks until another 
thread/process releases enough leases.
Parameters:
qty - number of leases to acquire
</pre></code>

<code><pre>
public boolean acquire(long time,
                       TimeUnit unit)
    &nbsp;
Acquire 1 lease, reducing the number of available leases by 1. If there are no leases 
currently available, this method blocks until another thread/process calls release() 
or until the specified timeout elapses.
Parameters:
time - amount of time to block until leases are available
unit - time unit
Returns:
true if the lease was acquired, false if not
</pre></code>

<code><pre>
public boolean acquire(int qty,
                       long time,
                       TimeUnit unit)
    &nbsp;
Acquire qty leases, reducing the number of available leases by qty. If there are 
not enough leases currently available, this method blocks until another thread/process 
releases enough leases or until the specified timeout elapses.
Parameters:
qty - number of leases to acquire
time - amount of time to block until leases are available
unit - time unit
Returns:
true if the lease was acquired, false if not
</pre></code>

To release a lease use one of the release methods:
<code><pre>
public void release()
    &nbsp;
Releases a lease, increasing the number of available leases by one. If any 
threads/processes are trying to acquire a lease, then one is selected and 
given the lease that was just released.
    &nbsp;
There is no requirement that a thread that releases a lease must have 
acquired that lease by calling acquire(). Correct usage of a semaphore is 
established by programming convention in the application.
</pre></code>

<code><pre>
public void release(int qty)
    &nbsp;
Releases the given number of leases, increasing the number of available 
leases by that amount. If any threads/processes are trying to acquire 
leases, then one is selected and given the leases that were just released. 
If the number of available leases satisfies its request then it is 
unblocked otherwise it will block until sufficient leases are available. 
If there are still leases available after this thread/process has been 
satisfied, then those leases are assigned in turn to other threads trying 
to acquire leases.
    &nbsp;
There is no requirement that a thread that releases a lease must have 
acquired that lease by calling acquire. Correct usage of a semaphore is 
established by programming convention in the application.
    &nbsp;
Parameters:
qty - number of leases to release
</pre></code>
