<h2>SRTI v1.00.00 - RTI Lib API:</h2>
		<p>This section provides extra details on the functionality of the RTI Lib API.</p>
		
<br>
		
<h3>Brief Overview:</h3>
		<p>The <b>RTI Lib API</b> (Application Programming Interface) is a class that contains a 
		series of public functions to help create and manage a connection with the RTI Server,
		and to publish / subscribe data with the RTI Server. Functionality like creating a 
		connection, disconnecting, publishing a message, subscribing to a message, or waiting
		for the next available message by name, can each be accomplished with a single 
		function call.</p>
		<p>The exact functionality behind these functions is hidden from the user. This level
		of abstraction was a conscious design decision. In future
		or alternate versions of the SRTI, the low-level backend code can be modified (both
		the RTI Server and RTI Lib API are dependent on each other, and would have to be modified
		concurrently), while still maintaining the same function names and parameters. Modfication
		of backend functionality may be desired for improved performance, at expense of certain
		features (using a strict message format rather than flexible JSON, or not supporting
		networked simulation systems across distributed computers, for example).</p>
		<p>The RTI Server does not need to be rewritten to support other languages, but in
		some cases, the RTI Lib API might. It was programmed to consist of simplified functions
		that can be duplicated in other languages, provided they support "sockets," and "JSON parsing."</p>

<br>

<h3>How To Use:</h3>
		<p>The RTI Lib API (Java version) is included in the .jar file that contains the RTI Server.
		Regarding SRTI v2.00.00, it is not required for the user to directly utilize the RTI Lib API;
		The RTI Wrapper manages and calls each function when required. 
		The user would only need to concern themselves with the functionality of the RTI Lib API if
		they want to understand the underlying structure of the SRTI system, or if they are preparing
		to write their own RTI Wrapper for their computer language of choice (which in some cases,
		may also require rewriting the RTI Lib API from scratch).</p>
		<p>If using SRTI v1.00.00, the user would need to use the RTI Lib API directly, and would
		need to study its available functions more closely.</p>
		<p>A full list of public API functions can be found here: 
		<a href="https://github.com/ICoR-code/SRTI/blob/master/SRTI_Documentation/SRTI_v01_00_01_Documentation.pdf" target="_blank">
		https://github.com/ICoR-code/SRTI/blob/master/SRTI_Documentation/SRTI_v01_00_01_Documentation.pdf</a>.</p>
		<p>The source code for the RTI Lib API (Java version is considered to be the master standard)
		can be found here: 
		<a href="https://github.com/ICoR-code/SRTI/tree/master/SRTI_Source/v1_v2_Java_Server_Client_Source/SRTI_v1_00_00" target="_blank">
		https://github.com/ICoR-code/SRTI/tree/master/SRTI_Source/v1_v2_Java_Server_Client_Source/SRTI_v1_00_00</a>. 
		<b>RTILib.java</b> is the main class for the RTI Lib API.</p>
		<p>The list of API functions is reproduced here for reference:</p>
<table>
			<tr>
				<th>Function</th>
				<th>Definition</th>
			</tr>
			<tr>
				<th>public RTILib()</th>
				<td>Constructor to create a new instance of RTILib to be able to use the API.</td>
			</tr>
			<tr>
				<th>public RTILib(RTISim rtiSim)</th>
				<td>Constructor to create a new instance of RTILib to be able to use the API. Passes in an instance of the simulator if it extends from “RTISim” (interface within RTILib), allows automatic callbacks.</td>
			</tr>
			<tr>
				<th>public void setSimName(String newName)</th>
				<td>Set simulator name to be used in RTILib, to set message “source” and make easier to trace on server side. Highly recommended.</td>
			</tr>
			<tr>
				<th>public void setTcpOn(boolean tcp)</th>
				<td>Introduced in v0.54. Set TCP on or off (feature where all messages sent through RTILib must receive a response to confirm it was received, else it is resent up to three times). SRTI already uses TCP, but this is a supplementary implementation.</td>
			</tr>
			<tr>
				<th>public void setReconnectTimeLimt(long timeLimit)</th>
				<td>Introduced in v0.61. Set a thread that checks every “timeLimit” milliseconds to see if any updates were received by the RTI Server in that time. If not, assume disconnection occurred, and begin reconnection.</td>
			</tr>
			<tr>
				<th>public int connect(String hostName, String portNumber)</th>
				<td>Connect to the RTIServer. The RTIServer must already be open, and the hostname and portnumber must match the instance of the RTIServer to connect successfully.</td>
			</tr>
			<tr>
				<th>public int reconnect()</th>
				<td>Introduced in v0.61. Close socket (if open), open new socket using same parameters last used in “connect” function, subscribe to messages subscribed in the past, plus “latest” message in Server memory.</td>
			</tr>
			<tr>
				<th>public int reconnect (String lastMessageName, String lastMessageContent)</th>
				<td>Introduced in v0.61. Same as “reconnect(),” but also resends message with “lastMessageName” and “lastMessageContent.” Used when reconnect occurs after a sent message doesn’t get TCP confirmation.</td>
			</tr>
			<tr>
				<th>public int disconnect()</th>
				<td>Disconnect from the RTIServer. Recommended to call at the end of a simulation for safe disconnection.</td>
			</tr>
			<tr>
				<th>public int subscribeTo(String messageName)</th>
				<td>Subscribe to a message. If the RTIServer receives any messages by this name, it will forward message to this simulation. This only needs to be called once per message name, at the beginning of a simulation, and all messages by this name after this function call can be received.</td>
			</tr>
			<tr>
				<th>public int subscribeToMessagePlusHistory (String messageName)</th>
				<td>Introduced in v0.54. Subscribe to a message, plus all messages of that type the server had received before the simulation joined.</td>
			</tr>
			<tr>
				<th>public int subscribeToMessagePlusLatest(String messageName)</th>
				<td>Introduced in v0.61. Subscribe to a message, plus the latest message (based on timestamp) of that type the server had received before the simulation joined.</td>
			</tr>
			<tr>
				<th>public int subscribeToAll()</th>
				<td>Automatically subscribe to all messages. The simulation will not miss any messages received by the RTIServer, but most of the data may be irrelevant and network traffic might slow down system.</td>
			</tr>
			<tr>
				<th>public int subscribeToAllPlusHistory()</th>
				<td>Automatically subscribe to all messages, plus all messages the server had received before the simulation joined. The RTIServer automatically saves all messages in memory to allow this.</td>
			</tr>
			<tr>
				<th>public int publishTo(String messageName)</th>
				<td>Set simulation to be able to publish messages by name. Currently not in use as of v0.50: any simulation can send any message without permissions check.</td>
			</tr>
			<tr>
				<th>public int publish(String name, String content)</th>
				<td>Publish message “name” with content “content.” “Name” is the name of the message to allow subscribing simulations to receive it. “Content” is a JSON-formatted message with relevant data to share.</td>
			</tr>
			<tr>
				<th>public int sendWithoutAddingToTcp (String name, String content, String timestamp, String source)</th>
				<td>Introduced in v0.61. NOT USED BY SIMULATION. Used to resend a TCP message without re-adding the message again to the TCP buffer (list being checked for whether to resend messages).</td>
			</tr>
			<tr>
				<th>public int receivedMessage(String message)</th>
				<td>NOT USED BY SIMULATION, but by another part of RTILib. Handles action when receiving new message from RTIServer, either to callback simulation or add to buffer to be accessed later.</td>
			</tr>
			<tr>
				<th>public int setTcpResponse(boolean setResponse, String message)</th>
				<td>Introduced in v0.61. NOT USED BY SIMULATION. Used by thread receiving messages from RTI Server to confirm a message was received.</td>
			</tr>
			<tr>
				<th>public int handleTcpResponse(String name, String content, String timestamp, String source, String message)</th>
				<td>Introduced in v0.61. NOT USED BY SIMULATION. Add message to TCP buffer to check if confirmation gets received later, if tcp setting is true.</td>
			</tr>
			<tr>
				<th>public int checkTcpMessage()</th>
				<td>Introduced in v0.61. NOT USED BY SIMULATION. Check TCP buffer periodically, resend messages if not confirmed to be received, and if not received after multiple attempts, begin “reconnect()” to RTI Server.</td>
			</tr>
			<tr>
				<th>public String getNextMessage()</th>
				<td>Get next message saved in RTILib buffer, removes from list after retrieval. Returned as full JSON message. If no messages received yet, return null or empty string.</td>
			</tr>
			<tr>
				<th>public String getNextMessage(int millisToWait)</th>
				<td>Get next message saved in RTILib buffer, removes from list after retrieval. Returned as full JSON message. If no messages received, wait up to “millisToWait” milliseconds for message before returning null.</td>
			</tr>
			<tr>
				<th>public String getNextMessage(Integer millisToWait)</th>
				<td>Same as “public String getNextMessae(int millisToWait)”, but with different data format for “millisToWait.”</td>
			</tr>
			<tr>
				<th>public String getNextMessage(String messageName)</th>
				<td>Get next message of name “messageName” saved in RTILib buffer, removes from list after retrieval. Returned as full JSON message. If no messages received yet, return null or empty string.</td>
			</tr>
			<tr>
				<th>public String getNextMessage(String messageName, int millisToWait)</th>
				<td>Get next message of name “messageName” saved in RTILib buffer, removes from list after retrieval. Returned as full JSON message. If no messages received yet, wait up to “millisToWait” milliseconds.</td>
			</tr>
			<tr>
				<th>public String waitForNextMessage()</th>
				<td>Get next message, wait indefinitely until a message is received. Returned as full JSON message. If message is never received from RTIServer, stays within infinite loop.</td>
			</tr>
			<tr>
				<th>public String getJsonObject(String name, String content)</th>
				<td>Use RTILib to parse out object from JSON message. “name” is the name of the parameter in the JSON message, and “content” is the original JSON message in String format. May return a sub-JSON object that requires further parsing.</td>
			</tr>
			<tr>
				<th>public String getJsonObjectFast (String name, String content)</th>
				<td>Introduced in v0.61. Experimental option to get the value of a parameter from a JSON object without JSON parsing for faster execution. Best used on simple messages.</td>
			</tr>
			<tr>
				<th>public String getJsonString(String name, String content)</th>
				<td>Same as “public String getJsonObject(String name, String content)” but forces “string” value instead of “object.” SRTI forces string format regardless, so should return similar value, possibly different formatting.</td>
			</tr>
			<tr>
				<th>public String getJsonStringFast (String name, String content)</th>
				<td>Introduced in v0.61. See “getJsonObjectFast,” but for “getJsonString.”</td>
			</tr>
			<tr>
				<th>public String[] getJsonArray(String content)</th>
				<td>Returns one-dimensional array of strings parsed from JSON string “content.” “Content” must be an explicit JSON array, else error might occur in parsing.</td>
			</tr>
			<tr>
				<th>public String getStringNoQuotes(String content)</th>
				<td>Optional function to remove outside quotations on a string if exists. For example, content “ “hello” “ is returned as “hello”. Sometimes necessary to fix JSON parsing using RTILib API.</td>
			</tr>
			<tr>
				<th>public String getMessageName(String originalMessage)</th>
				<td>Return message “name” from JSON message “originalMessage”. The name is used as an ID to subscribe or for simulation to know what to expect inside.</td>
			</tr>
			<tr>
				<th>public String getMessageTimestamp(String originalMessage)</th>
				<td>Return message “timestamp” from JSON message “originalMessage.” Represents system time in milliseconds (epoch time) when message was originally sent from source.</td>
			</tr>
			<tr>
				<th>public String getMessageSource(String originalMessage)</th>
				<td>Return message “source” from JSON message “originalMessage.” Represents the name of the simulation that originally sent the message, other simulations might handle choose to handle based on source.</td>
			</tr>
			<tr>
				<th>public String getMessageContent(String originalMessage)</th>
				<td>Return message “content” from JSON message “originalMessage.” Represents the actual content being shared from the simulation, typically in JSON format.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, String contentNewObject)</th>
				<td>Add JSON object parameter to “originalJson” (can be “” if making brand new JSON string) of name “nameNewObject” and string content “contentNewObject”. Returns a new JSON string with the new object.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, int contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “int”.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, float contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “float”.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, long contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “long”.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, double contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “double”.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, char contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “char”.</td>
			</tr>
			<tr>
				<th>public String setJsonObject(String originalJson, String nameNewObject, boolean contentNewObject)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being of type “boolean”.</td>
			</tr>
			<tr>
				<th>public String setJsonArray(String originalJson, String nameNewObject, String[] contentNewArray)</th>
				<td>Same as “public String setJsonObject(String origianlJson, String nameNewObject, int contentNewObject)”, but with the new content value being a one-dimensional array of type “string.”</td>
			</tr>		
			<tr>
				<th>public void printVersion()</th>
				<td>For debugging purposes, prints out the version of SRTI (example: “v0.50”).</td>
			</tr>
			<tr>
				<th>public void setDebugOutput(boolean setDebugOut)</th>
				<td>Sets whether or not to print out additional debugging information during execution, passing “setDebugOut” to “false” will result in less information taking up console output.</td>
			</tr>
			<tr>
				<th>public void setDebugFileOutput(Boolean setFileDebugOut)</th>
				<td>Introduced in v0.61. Set whether or not to print out debugging information to file during execution, to be studied by user after execution.</td>
			</tr>
			<tr>
				<th>public setDebugGUI(Boolean setGUIOut)</th>
				<td>Introduced in v0.61. Set whether or not to print out debugging information to visual interface during execution, to be studied live by user during execution.</td>
			</tr>	
			<tr>
				<th>public void printLine(String line)</th>
				<td>NOT USED BY SIMULATION. Used internally to handle printing out debugging information.</td>
			</tr>				
			
</table>