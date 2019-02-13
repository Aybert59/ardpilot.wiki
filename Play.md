And here is the robot control tower. You'll find an overview of operations at the bottom of this page; details will be provided in the "Detailed information" chapter (not yet available)

![The main screen](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/ScreenScanView.jpg)

### Top row, from left to right : 
1. `Environment` : currently displays the top ten Access Points SSIDs, visible from the robot. In the future will report anything the sensors can measure.
2. `Santé` : update the robot health indicators displayed one the page : 
   - The compas
   - The battery level ("Voltage" meter)
   - The Arduino system free memory ("Memory free" meter)
   
   All these are updated upon startup, however dot not hesitate to refresh them from time to time.
3. `Ping` : you have a communication problem if this one turns red. It is updated every five seconds or so - sometimes the robot would not answer fast enough and it may turn red. Just click on the button to check.
4. `Test` : just do whatever you want with this one, it's used for new developments.
5. `Led On/Off` : switches the LED on the robot. If this one does not work, nothing else will. Good debugging tool
6. `Load script` : instead of repeating clicks on the web page, you can also run scripts that will drive the robot. Scripts are bash files found under the `node/Scripts` directory, a few samples are provided.  Click on the text field to select one.
7. `Run Script` and `Stop Script` : should I really explain ?
8. `Servo1` : drives and reports the position of the front Servo of the turret (units in °)
9. `Servo2` : drives and reports the position of the base Servo of the turret (units in °)
10. `Load config` : reloads the config parameters (file "ardpilot.conf"). Useful to send any new parameter to the robot, useful for tuning functions under development.
11. `Save Logs to` : should you want to rename the default log file, in order to keep it, instead of having it erased during next session
12. `Shutdown` : puts the robot in storage position and kills all the processes.
### Second row, from left to right : 
1. The console. This is where the system talks, when no widget is designed to display the information. You'll notice that the parts under development often talk directly in the terminal, from where you launched the server...
2. The compas. This is actually a round Vu-meter, with a needle that never crosses the 0/3660 value... It is updated after each robot movement and displys its heading. Should you move the robot by hand, click on the compass to get it updated.
3. The Voltage and Free memory meters : see item 2 (Santé) of the top row
4. `Front Dist` : perform a distance measure from the front distance sensor of the robot, and dispaly the value in the console.
5. `Top Wifi` : scans the WIFI access points and display the top 10 SSIDs in the console
6. `Wifi Ref` : scans the top 10 WIFI access points in each four cardinal directions, then update the WIFI matrices reference file (if -1 in the text box, creates a new reference matrix; if a positive value is entered, it updates the matrix which number is specified, by averaging the values)
7. `Locate` : scans the top 10 WIFI access points in each four cardinal directions, then calculates the closest matrix from the reference file. (so far the result is displayed as a matrix number in the terminal - the plan is to highlight the location in the map displayed in the `Plan` tab, at the bottom of the page)

### Bottom row, `Scan` tab
The 3 button blocks will trigger robot movements. Common to all movements (but tests 4. and 5. below) : 
- before moving, the turret places the distance sensor in the movement direction. If an obstacle is detected, the movement is stopped.
- after moving, the compass is updated. The button is colored in green if the movement has finished as expected, in red if it has been stopped by an obstacle.

1. `Spot Turn` : makes the robot turn in place (one wheel moves forward, the other backwards) until the robot heads to the angle specified in the associated text box (+/- 5°). Useful when there is not much space around.
2. `Turn` : makes the robot turn  (one wheel moves only) until the robot heads to the angle specified in the associated text box (+/- 5°)
3. `Large Turn` : makes the robot turn (The two wheels moves forward, one faster than the other) until the robot heads to the angle specified in the associated text box (+/- 5°). Useful to turn round an obstacle.

4. `Test roue D` : activate the right wheel at the speed specified in the text box (from -1500 to 1500 as used in Arduino programming). Useful for engine calibration and debugging only.
5. `Test roue G` : activate the left wheel at the speed specified in the text box (from -1500 to 1500 as used in Arduino programming). Useful for engine calibration and debugging only.

6. `Avant` : move the robot forward, at the speed specified in the text box (from -1500 to 1500 as used in Arduino programming). The text box accepts a second optional value : the number of centimeters to run before stopping. Should follow a straight line if you have properly calibrated the two engines.
7. `Avant sur Cap` : same as above, constraining the heading direction to the compas value. Will let you discover the distortion of the magnetic field around the robot 😄 
8. `Suivre Droite` : same as 6., constraining the direction by keeping a regular distance with the right obstacle. Ideal to run along a wall at the right side of the robot.
9. `Suivre Gauche` : same as above, to follow a wall on the left.

10. `Path Left` : (under development) scan the obstacles on the left side, find a path, then move in front of the path entry
11. `Path right` : same as above, scan the right side.

12. `Horizon` : scan the distances from left to right in front of the robot, by browsing the distance sensor through a 180° sector. Display the result in the graph widget at the bottom. Use the top right menu of the graph widget to interact, such as printing the result. Very useful for you to understand how the robot "sees" its environment through the distance sensor.
13. `Vertical` :  same as above, but on a front vertical scope.

### Bottom row, `Plan` tab
![The main screen with the Map](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/SceenMapView.jpg)

The movement buttons are kept in this tab. We remove the distance scanner graphs, and present here the interactive map of the robot playground (the one you describe in the `plan.csv` config file).
You can click on the map, the event is sent to the server.... but nothing more yet. It will be used for many purpose I have in mind : 
- request the robot to move towards a particular location
- display the current robot position
- display any measured value from any sensor, at the location it has been measured
- etc...

### Bottom row, `TBD` tab
Guess what...
