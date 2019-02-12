And here is the robot control tower. You'll find an overview of operations at the bottom of this page; details will be provided in the "Detailed information" chapter (not yet available)

![The main screen](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/ScreenScanView.jpg)

Top row, from left to right : 
1. `Environment` : currently displays the top ten Access Points SSIDs, visible from the robot. In the future will report anything the sensors can measure.
2. `Santé` : update the robot health indicators displayed one the page : 
   - The compas
   - The battery level ("Voltage" meter)
   - The Arduino system free memory ("Memory free meter")
   
   All these are updated upon startup, however dot not hesitate to refresh them from time to time.
3. `Ping` : you have a communication problem if this one turns red. It is updated every five seconds or so - sometimes the robot would not answer fast enough and it may turn red. Just click on the button to check.