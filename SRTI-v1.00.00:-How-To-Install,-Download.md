<h2>How To Install / Download:</h2>
                <p>SRTI v1.00.00 is the core, basic version of the SRTI. 
		It is open-source, and a pre-compiled version is available for download.</p> 
		<p>No installation of the SRTI is required to open and run the SRTI. However,
		your computer system must have a version of the <b>Java Runtime Environment (JRE)</b> 
		installed to run the RTI Server. 
		Additionally, your system may also require installation of your language library 
		of choice, to support simulators written in different programming languages.</p>
		<p><b>All download links here can optionally be replaced by going to the "Releases" page on the SRTI GitHub website: <a href="https://github.com/ICoR-code/SRTI/releases">https://github.com/ICoR-code/SRTI/releases</a>.</b></p>
<br> 
		
<h3>Downloading SRTI v1.00.00:</h3>
		<p>Go to the following Github URL: 
		<a href="https://github.com/ICoR-code/SRTI/tree/master/SRTI_Compiled/SRTI_v1_00_00" 
		target="_blank">https://github.com/ICoR-code/SRTI/tree/master/SRTI_Compiled/SRTI_v1_00_00</a></p>
		<p>SRTI v1.00.00 requires 2 main components: 1 instance of the <b>"RTI Server,"</b>, 
		and 'n' instances of simulators (provided by the user). The user's simulator(s) also makes
		use of the RTI Lib API to connect with the RTI Server: both the API and the Server 
		are stored in the same .jar file, but the user will need to copy different instances
		of the same file for each folder location.</p>
		<p>The file containing the RTI Server is called: </p>
		<ul>
			<li>SRTI_v1_00_02.jar</li>
		</ul>
<p>If the user's simulator code does not support accessing Java code inside a .jar file, a C++ version (compiled as a .dll library) is also provided for the RTI Lib API. This does not contain a version of the RTI Server (communication between the RTI Server and RTI Lib API relies on sockets, a cross-platform, cross-language paradigm). The file containing the RTI Lib API is called:</p>
                <ul>
                       <li>SRTI_v1_00_01.dll</li>
                </ul>
		<p>To run an instance of a SRTI v1.00.00 project, first launch the RTI Server. Then 
		launch each individual simulator, which will use the RTI Lib API to
		connect to the open instance of the RTI Server.</p>
		<p>To run the RTI Server, double-click on the .jar file. A simplified Java-Swing-based GUI
		will open to indicade the Server is active, and to indicate any messages it receives. 
		Alternatively, this program can be launched through the command line to observe additional
		log output. An optional "settings.txt" file can be placed in the same directory as the RTI Server
		to set certain properties (see Github for example).</p>
		
<br>
		
<h3>Downloading / Compiling SRTI v1.00.00 Source Code (optional):</h3>
		<p><i>This is only recommended if the pre-compiled executable files do not run 
		successfully on your machine, or if you need to modify the source code of the SRTI.</i></p>
		<ol>
		<li>Go to the following Github URL: 
			<a href="https://github.com/ICoR-code/SRTI/tree/master/SRTI_Source" target="_blank">
			https://github.com/ICoR-code/SRTI/tree/master/SRTI_Source</a></li>
			<ol>
				<li>The folder "/v1_v2_Java_Server_Client_Source/SRTI_v1_00_00/" contains code for the RTI Server and RTI Lib API.</li>
			</ol>
		<li>Download the source code.</li>
		<li>Install Java Development Kit (JDK) 8 or higher.</li>
			<ol>
				<li><b>Installing JDK:</b> see 
				<b><a href="https://www.oracle.com/java/technologies/javase-downloads.html" target="_blank">
				https://www.oracle.com/java/technologies/javase-downloads.html</a></b>.</li>
				<li>The SRTI Java files were originally programmed in the <b>Eclipse Java IDE</b> (v.2018-12). 
				You may choose to install Eclipse 
				(<b><a href="https://www.eclipse.org/" target="_blank">https://www.eclipse.org/</a></b>) 
				and import the file structure as a new project,
				or to use an alternative method to edit / compile the original Java code.</li>
			</ol>
<li>Simulators provided from the user must be modified and re-compiled to make use of the RTI Lib API (import the library, call functions to connect to the RTI Server, subscribe to messages, etc.). After re-compiling once, the simulator does not necessarily need to be compiled again if the overall simulation system design changes (if messages it subscribes to are provided by different plug-and-play simulators, for example).</li>
		</ol>
		
<br>
