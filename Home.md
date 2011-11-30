## What is Curator?
Curator _n ˈkyoor͝ˌātər_: a keeper or custodian of a museum or other collection - A ZooKeeper Keeper.

Curator is a set of Java libraries that make using [Apache ZooKeeper](http://zookeeper.apache.org/) much easier. While ZooKeeper comes bundled with a Java client, using the client is non-trivial and error prone. 

## FAQ
Please see the [[FAQ]] page.

## Components
<table>
<tr valign="top">
<td>[[Client]]</td><td>A replacement for the bundled <code>ZooKeeper</code> class that takes care of some low-level housekeeping and provides some useful utilities</td>
</tr><tr valign="top">
<td>[[Framework]]</td><td>The Curator Framework is a high-level API that greatly simplifies using ZooKeeper. It adds many features that build on ZooKeeper and handles the complexity of managing connections to the ZooKeeper cluster and retrying operations.</td>
</tr><tr valign="top">
<td>[[Recipes]]</td><td>Implementations of some of the common ZooKeeper "recipes". The implementations are built on top of the Curator Framework</td>
</tr><tr valign="top">
<td>[[Utilities]]</td><td>Various utilities that are useful when using ZooKeeper.</td>
</tr><tr valign="top">
<td>[[Errors]]</td><td>How Curator deals with errors, connection issues, recoverable exceptions, etc.</td>
</tr><tr valign="top">
<td>[[Extensions]]</td><td>Optional/extension recipes for vertical uses.</td>
</tr>
</table>

## Logging and Tracing
Curator is logging and tracing neutral. The Curator code is instrumented with logging and tracers but uses a driver mechanism that allows easy integration into your preferred logging and tracing frameworks. See details here: [[Logging and Tracing]].

## Maven
Curator binaries are published to Maven Central. The dependency specs are:

Curator Client:
<code><pre>
&lt;dependency>
    &lt;groupId>com.netflix.curator&lt;/groupId>
    &lt;artifactId>curator-client&lt;/artifactId>
    &lt;version>version-number&lt;/version>
&lt;/dependency>
</pre></code>

Curator Framework:
<code><pre>
&lt;dependency>
    &lt;groupId>com.netflix.curator&lt;/groupId>
    &lt;artifactId>curator-framework&lt;/artifactId>
    &lt;version>version-number&lt;/version>
&lt;/dependency>
</pre></code>

Curator Recipes:
<code><pre>
&lt;dependency>
    &lt;groupId>com.netflix.curator&lt;/groupId>
    &lt;artifactId>curator-recipes&lt;/artifactId>
    &lt;version>version-number&lt;/version>
&lt;/dependency>
</pre></code>

