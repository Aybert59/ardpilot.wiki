### Writing a simple script saves a lot of time : 

`cd $HOME/projets/node`

`../ardpilot/bin/ardpilot $*`

Currently it accepts only one parameter : 
- `-o LogFileName` should you need to save the logs

### To launch the system, follow these instructions : 
1. on the Linux server, run the above script
2. wait a few seconds for the node server to sart, and display its welcome words in the terminal "Node.js server running at 127.0.0.1, 8080"
3. load the web page into your browser "http://\<your linux server IP\>:8080/index.html"
4. in the web page there is a console displayed, where you'll get the following message after another few seconds : "You're properly connected to the server. You can switch the robot on"
5. plug in the power to the Arduino board of the robot. 

Wait again for the WIFI conection to the access point, then the robot will display a few welcome message on the web page console, among which the access point it is connected to, and its IP address. 

### Once you're done, 
click on the shutdown button on the web page, which will put the robot in a rest position, and stop all the software (the server and the node.js). Then unplug the Arduino power.

