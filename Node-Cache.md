## Description
A Path Cache is used to watch a ZNode. Whenever a child is added, updated or removed, the Path Cache will change its state to contain the current set of children, the children's data and the children's state.

## Participating Classes
* NodeCache
* NodeCacheListener
* ChildData

## Usage
### Creating a PathChildrenCache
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
