<h2>SRTI v1.00.00 - Execution (without GUI):</h2>
		<p>This is a reminder of the steps to take to start an SRTI v1.00.00 system.
		Installing the Java Runtime Environment (JRE) is the minimum requirement 
		to run the SRTI and its components.</p> 

<br> 
		
<h3>Ordered Steps to Execute:</h3>
		<p>You can generally follow these steps to manually launch an SRTI v1.00.00 system.</p>
		<ol>
			<li>Start the RTI Server.</li>
			<ol>
				<li>Download and double-click on SRTI_v1_00_02.jar. A small window should appear 
				listing the hostname and portnumber.</li>
				<li>To set certain configuration details for the RTI Server, download "settings.txt" 
				and place in the same file directory.</li>
			</ol>
			<li>Launch each individual simulator.</li>
			<ol><li>Simulators will wait until the messages they are subscribed to are available.
				The user may wish to open simulators in a specific order to prevent issues at launch, 
				or to program some 
				additional simulator to help manage larger systems.</li></ol>
			<li>To end the simulation system, close the Server GUI.</li>
			<ol>
				<li>Each connected simulator should quit automatically, or 
				throw an error and remain open, depending on the language.
				Check and close each simulator manually if necessary to avoid
				ghost processes.</li>
			</ol>
		</ol>
		<p>Running each simulator manually can be tedious for large simulation systems 
		(as an example, if you have 10 simulators, you could need to have 10 command line / terminal
		windows active). A batch file to run a series of commands to open the RTI Server and 
		each simulator is recommended for large systems.</p>
		
<br>