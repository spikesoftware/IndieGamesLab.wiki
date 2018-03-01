The service handles messages posted to the IGL backgone and is intended to be hosted on a different server than the machine where the client is running.  The service is a .Net library that provides a pattern for hosting a service that receives messages from clients.
<h1>IRoleTask</h1>
The role task interface defines the methods that an IGL service task must implement.
<pre lang="csharp">public interface IRoleTask
{
 /// &lt;summary&gt;
 /// Event called when a GameEvent has been successfully processed.
 /// &lt;/summary&gt;
 event EventHandler&lt;GamePacketArgs&gt; OnGamePacketCompleted;
 /// &lt;summary&gt;
 /// Event called when a failure has happened processing a GameEvent.
 /// &lt;/summary&gt;
 event EventHandler&lt;GamePacketErrorArgs&gt; OnGamePacketError;

 Task ProcessReceivedMessage(Task&lt;IEnumerable&lt;BrokeredMessage&gt;&gt; task);
}</pre>
<h1>RoleTaskRunner</h1>
The RoleTaskRunner exposes a static method for launching an IGL service task.
<pre lang="csharp">public static async Task RunAsync(CancellationToken cancellationToken, string queueName, int batchSize, TimeSpan serverWaitTime) where TRoleTask : IRoleTask, new()
</pre>
