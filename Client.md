
## IMPORTANT NOTE
The Curator Client is a low-level API. It is strongly recommended that you use the Curator [[Framework]] instead of directly using CuratorZookeeperClient.

## Background
CuratorZookeeperClient is a wrapper around ZooKeeper's Java client that makes client access to ZooKeeper much simpler and less error prone. It provides the following features:

* Continuous connection management - ZooKeeper has many caveats regarding connection management (see the ZooKeeper FAQ for details). CuratorZookeeperClient takes care of most of them automatically.
* Operation retry utilities - a method for retrying operations is provided
* Test ZooKeeper server - an in-process, self-contained ZooKeeper test server is provided that can be used for test cases and experimentation

## Method Documentation
<table>
<tr valign="top">
<th>Method</th>
<th>Description</th>
</tr><tr valign="top">
<td><i>Constructor</i></td>
<td>Create a connection to a given ZooKeeper cluster. You can pass in an optional watcher. You must provide a Retry Policy.</td>
</tr><tr valign="top">
<td>getZooKeeper()</td>
<td>Returns the managed ZooKeeper instance.<br>
<b>IMPORTANT NOTES:</b>
<ul>
<li>It takes time for a connection to complete, you should validate that the connection is complete before using other methods</li>
<li>The managed ZooKeeper instance can change due to certain events. Do not hold on to the instance for long periods. Always get a fresh reference from getZooKeeper()</li>
</td>
</tr><tr valign="top">
<td>isConnected()</td>
<td>Returns true if the ZooKeeper client is currently connected (this can always change due to errors)</td>
</tr><tr valign="top">
<td>blockUntilConnectedOrTimedOut()</td>
<td>A convenience method that blocks until the initial connection is successful or times out</td>
</tr><tr valign="top">
<td>close()</td>
<td>Close the connection</td>
</tr><tr valign="top">
<td>setRetryPolicy()</td>
<td>Change the retry policy</td>
</tr><tr valign="top">
<td>newRetryLoop()</td>
<td>Allocate a new Retry Loop - see details below</td>
</tr>
</table>

## Retry Loop
For a variety of reasons, operations on a ZooKeeper cluster can fail. Best practices dictate that these operations should be retried. The Retry Loop mechanism provides the means to do this. <b>Every operation should be wrapped in a retry loop</b>. Here's the canonical usage:
<code><pre>
RetryLoop retryLoop = client.newRetryLoop();
while ( retryLoop.shouldContinue() )
{
   try
   {
       // perform your work
       ...
       // it's important to re-get the ZK instance as there may have been an error and the instance was re-created
       ZooKeeper      zk = client.getZookeeper();    
       retryLoop.markComplete();
   }
   catch ( Exception e )
   {
       retryLoop.takeException(e);
   }
}
</pre></code>

The Retry Loop maintains a count of retries and determines if a given error is retry-able. If an operation is a candidate for retrying, the Retry Policy is invoked to determine if the retry should proceed.

As a convenience, RetryLoop has a static method that takes a Callable to perform a complete retry loop on. E.g.
<code><pre>
RetryLoop.callWithRetry(client, new Callable<Void>()
{
      @Override
      public Void call() throws Exception
      {
          // do your work here - it will get retried if needed
          return null;
      }
});
</pre></code>

## Retry Policies
A retry policy is a mechanism to alter retry behavior. It is abstracted by the RetryPolicy interface which has one method:<br>
<code>public boolean      allowRetry(int retryCount, long elapsedTimeMs);</code><br>
Before a retry is attempted, allowRetry() is called with the current retry count and the elapsed time of the operation. If the policy allows it, the retry is attempted. If not, an exception is thrown.

Several retry policy implementations are provided (in the package <code>com.netflix.curator.retry</code>):
<table>
<tr valign="top">
<th>Policy Name</th>
<th>Description</th>
</tr><tr valign="top">
<td>ExponentialBackoffRetry</td>
<td>Retry policy that retries a set number of times with increasing sleep time between retries</td>
</tr><tr valign="top">
<td>RetryNTimes</td>
<td>Retry policy that retries a max number of times</td>
</tr><tr valign="top">
<td>RetryOneTime</td>
<td>A retry policy that retries only once</td>
</tr><tr valign="top">
<td>RetryUntilElapsed</td>
<td>A retry policy that retries until a given amount of time elapses</td>
</tr>
</table>
