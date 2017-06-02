### FAQ Related to MDW Core Developer Setup 

1.	General Error :
The other folder is not visible in the mdw folder .

Solution :

•	refresh the project once. 
•	Expand the mdw project, click View Menu then Show All Tasks

2.	General Error :
Server view not available in eclipse 

Solution :

If the server view is not at all present in the list of views in eclipse . 
Try to install JST Server Adapters and JST Server Adapters Extentions. 
Here are the steps :+1: •	Help -> Install New Software
•	Choose "Neon - http://download.eclipse.org/releases/neon" site
•	Expand "Web, XML, and Java EE Development"
•	Check JST Server Adapters and JST Server Adapters Extentions
•	Click on install.

3.	General Error :
While installing the mdw designer plugin :
error :
“cannot complete the install because one or more required items not found” .

Solution :

use eclipse version Neon.2 Release (4.6.2). Any higher version of the eclipse other than this won’t work .

4.	Error while building :
Gradle does not find tools.jar while building the project .

Solution :

•	Make sure JDK8 is installed and environment variable is updated with path of JDK not JRE.
•	right click on the build task, then click on “open Gradle configuration”. Then click on the Java Home tab. 
•	Set the java home path there 
 

5.	Error while building :
mdw-hub:buildDist'grunt' is not recognized as an internal or external command,operable program or batch file.

Solution :

•	 make sure grunt cli is installed at the mdw-hub folder . If not follow the steps to install it.
•	if the issue still persists,  Restart the system .This is neded for the system environment variables to take effect.
•	then run build all . 



6.	Error while Tom cat server setup :
Error : 8080 port already in use

Solution :

Run the below command in the command prompt . this is to find the process using the port 8080 and kill the process. 

•	netstat -a -n -o | findstr :8080   
•	TaskKill  /PID  

Example  TaskKill.exe /2244

7.	Error while Tom cat server setup :
While accessing the localhost 
Error : 404 page not found error  . The tomcat homepage itself is not visible 

Solution :

•	Click on Window > Show view > Server or right click on the server in "Servers" view, select "Properties".
•	In the "General" panel, click on the "Switch Location" button.
•	The "Location: [workspace metadata]" should replace by tomcat server path
•	Open the Overview screen for the server by double clicking it.
•	In the Server locations tab , select "Use Tomcat location".
•	Save the configurations and restart the Server.

8.	Error while Tom cat server setup :
No Java compiler available

Solution :

Change the JRE to JDK in runtime environment

•	Double click on the server 
•	Click on Runtime Environment Tab 
•	Change the environment to java8 instead of workspace JRE

