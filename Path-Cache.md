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
public PathChildrenCache(CuratorFramework client,
                         String path,
                         PathChildrenCacheMode mode)
Parameters:
client - the client
path - path to watch
mode - caching mode
</pre></code>

PathChildrenCacheMode values:

* CACHE_DATA_AND_STAT - The cache will hold all the children, the data for each child node and the stat for each child node
* CACHE_DATA - The cache will hold all the children and the data for each child node. <code>ChildData.getStat()</code> will return <code>null</code>.
* CACHE_PATHS_ONLY - The cache will hold only the children path names. <code>ChildData.getStat()</code> and <code>ChildData.getData()</code> will both return <code>null</code>.

## General Usage
The cache must be started by calling <code>start()</code>. Call <code>close()</code> when you are through with the cache.

At any time, call <code>getCurrentData()</code> to get the current state of the cache. You can also register to be notified when a change occurs by calling:
<code><pre>
public void addListener(PathChildrenCacheListener listener)
     Add a change listener
Parameters:
listener - the listener
</pre></code>

## Error Handling
PathChildrenCache instances internally monitor a <code>ConnectionStateListener</code>. If a SUSPEND or LOST is received, the cache is reset (the <code>PathChildrenCacheListener</code> will receive a RESET). 