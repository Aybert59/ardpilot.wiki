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