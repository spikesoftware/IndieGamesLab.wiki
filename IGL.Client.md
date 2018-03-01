The client is used to send and receive messages from the IGL backbone and is intended to be used within an application (e.g., a game).  The client is a .Net library with limited dependencies (3.5 framework version, Json.Net) for compatibility with Unity, Construct2 and other game development engines.  The client has been bundled as a Nuget package for convenience.
<h1>Submitting messages to IndieGamesLab</h1>
An IGL client sends a message via the ServiceBusWriter containing a GameEvent.  The message sent contains a PlayerId that identifies the IGL Client sending the message.  The PlayerId is used to respond back to the IGL Client using the ServiceBusListener.
<h2>ServiceBusWriter.SubmitGameEvent()</h2>
The ServiceBusWriter class exposes a static method, SubmitGameEvent(), that will authenticate with IGL and submit a given GameEvent.
<h2>ServiceBusListener</h2>
The ServiceBusListener class monitors the IGL backbone for messages submitted addressed to the player.
<h1>Samples</h1>
Please find the following pages describing how to incorporate the client libraries:
<ul>
 	<li><a href="http://azuregames.azurewebsites.net/client/console-application/">Console Application</a></li>
</ul>