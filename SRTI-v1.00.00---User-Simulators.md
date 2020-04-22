<h2>SRTI v1.00.00 - User Simulations:</h2>
		<p>This section briefly discusses the program design pattern a person's
		simulator might use to utilize the RTI Lib API.
		</p> 
		<p>The general pattern is the following, in this order:</p>
		<ol>
		<li>Create new instance of RTI Lib API.</li>
		<li>Set a custom simulator name (which the RTI Server will use as reference).</li>
		<li>Connect to the RTI Server.</li>
		<li>Send a request to subscribe to specific messages by name.</li>
		<li>Complete main simulator logic, publishing and retrieving subscribed messages as
		required. When the simulator retrieves a message in the message cache of the 
		RTI Lib API, it is removed from the cache. If the simulator requests a message 
		that has not been received yet, it will either wait indefinitely or proceed 
		with an empty message. Messages and internal components are saved as 'string' 
		variables, and may need to be converted by the simulator for use.</li>
		<li>When all simulators have finished, call a function to disconnect 
		from the RTI Server.</li>
		</ol>

<br> 
		
<h3>Example User Simulation in Java:</h3>
<pre>
package simPackage;

import mainServer.RTILib;

public class Sim_01 {

	public static void main(String [] args){
		
		int countingNum = 0;
		int receivedNum = 0;
		
		RTILib rti = new RTILib();
		rti.setSimName("Sim01");
		rti.connect("localhost", "42012");
		rti.subscribeToMessagePlusHistory("M_Sim02");
		
		for (int i = 0; i < 999; i++){
			
			String message = rti.waitForNextMessage("M_Sim02");
			receivedNum = Integer.parseInt(rti.getJsonObject("newNum",rti.getMessageContent(message)));
			
			countingNum = countingNum + receivedNum;
			
			String newContent = rti.setJsonObject("", "newCount", countingNum);
			rti.publish("M_Sim01", newContent);
		}
		
		rti.disconnect();
	}
}		
</pre>
	
<br>