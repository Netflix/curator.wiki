## Description
A Node Cache is used to watch a ZNode. Whenever the data is modified or the ZNode is deleted, the Node Cache will change its state to contain the current data (or null if ZNode was deleted).

## Participating Classes
* NodeCache
* NodeCacheListener
* ChildData

## Usage
### Creating a NodeChildrenCache
<code><pre>
public NodeCache(CuratorFramework client,
                         String path)
Parameters:
client - the client
path - path to cache
</pre></code>

## General Usage
The cache must be started by calling <code>start()</code>. Call <code>close()</code> when you are through with the cache.

At any time, call <code>getCurrentData()</code> to get the current state of the cache. You can also register to be notified when a change occurs by calling <code>getListenable()</code> and then:
<code><pre>
public void addListener(NodeCacheListener listener)
     Add a change listener
Parameters:
listener - the listener
</pre></code>
