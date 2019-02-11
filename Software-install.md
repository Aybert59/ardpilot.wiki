The whole software is logically split in 4 groups, as described below. Downloading all the code to a single directory on a NAS makes it simple to use, when shared between the RaspberryPi (where you compile and run the server software, and node.js) and your favorite desktop (where you use the Arduino IDE, and the client browser). 
### Arduino software
1. You first need to download and install the Wifi library related to the Wifi device you use (here the Wifly library from Seed Studio)
2. Open all the .ino files, found under the `z_arpilot` directory, into your Arduino IDE. Normally you just have the following bunch of lines to adapt, depending on your particular configuration : 
   - lines 56 and 57 : the address and port the server listens to (the one you will compile on the Raspberry Pi)
   - lines 59 and 60 : the addresses of the various I²C devices (let's keep the default ones)
   - line 62 : the pin number for a LED (so useful for debugging), let's keep the default pin #13
   - line 64 to 67 : the pin numbers to control the distance sensors (see detail pages about the sensors number and choice)
   - line 106 to 107 : the list of your Wifi access points and their passwords (yes the robot is able to roam between multiple APs, should you use it within a large playground)
   - lines 221 to 228 : le pin numbers for the servos control. Yes I could have made it cleaner... Anyway it is the default pins proposed by the robot shield.
3. That's it, you can now compile and upload the Arduino.
### Server software
### Node.js config
### Browser client page
### Calibration and parameter files





< explain where to install what. Highlight necessary changes such as wifi APs. The plan. The wifi matrices. The js widget libraries, the arduino libraries >