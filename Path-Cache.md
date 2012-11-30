## Description
A Path Cache is used to watch a ZNode. Whenever a child is added, updated or removed, the Path Cache will change its state to contain the current set of children, the children's data and the children's state.

## Participating Classes
* PathChildrenCache
* PathChildrenCacheMode
* PathChildrenCacheListener
* ChildData

## Usage
### Creating a PathChildrenCache
<code><pre>
public PathChildrenCache(CuratorFramework client,
                         String path,
                         boolean cacheData)
Parameters:
client - the client
path - path to watch
cacheData - if true, node contents are cached in addition to the stat
</pre></code>

## General Usage
The cache must be started by calling <code>start()</code>. Call <code>close()</code> when you are through with the cache.

At any time, call <code>getCurrentData()</code> to get the current state of the cache. You can also register to be notified when a change occurs by calling <code>getListenable()</code> and then:
<code><pre>
public void addListener(PathChildrenCacheListener listener)
     Add a change listener
Parameters:
listener - the listener
</pre></code>

## Error Handling
PathChildrenCache instances internally monitor a <code>ConnectionStateListener</code>. If the connection state changes, the cache is reset (the <code>PathChildrenCacheListener</code> will receive a RESET). 