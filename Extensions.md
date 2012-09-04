## Description
The <code>curator-recipes</code> package implements the common recipes that are described in the ZooKeeper documentation. To avoid bloating that package, recipes/applications that have a vertical appeal will be put in separate "extension" packages using the naming convention <code>curator-x-<i>name</i></code>.

## Extensions
The current extensions are:
<table>
<tr valign="top">
<th>Extension</th>
<th>Description</th>
</tr>
<tr valign="top">
<td nowrap>[[Service Discovery]]</td>
<td>A system for using ZooKeeper as a service discovery mechanism. Service discovery is vital in distributed, SOA systems.</td>
</tr>
<tr valign="top">
<td nowrap>[[Service Discovery Server]]</td>
<td>A REST server for use with Curator Service Discovery. This server can be used for non-Java applications
that need to participate in the Curator Service Discovery.</td>
</tr>
<tr valign="top">
<td nowrap>[[ZKClient Bridge]]</td>
<td>A bridge between Curator and ZKClient. Useful for
projects that would like to use Curator but don't want to risk porting working code that uses
ZKClient.</td>
</tr>
</table>