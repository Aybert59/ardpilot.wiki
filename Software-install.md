The whole software is logically split in 4 groups, as described below. Downloading all the code to a single directory on a NAS makes it simple to use, when shared between the RaspberryPi (where you compile and run the server software, and node.js) and your favorite desktop (where you use the Arduino IDE, and the client browser). 
### Arduino software
1. You first need to download and install the Wifi library related to the Wifi device you use (here the Wifly library from Seed Studio)
2. Open all the `z_ardpilot.ino` files, found under the `z_ardpilot` directory, into your Arduino IDE. Normally you just have the following bunch of lines to adapt, depending on your particular configuration : 
   - lines 56 and 57 : the address and port the server listens to (the one you will compile on the Raspberry Pi)
   - lines 59 and 60 : the addresses of the various I²C devices (let's keep the default ones)
   - line 62 : the pin number for a LED (so useful for debugging), let's keep the default pin #13
   - line 64 to 67 : the pin numbers to control the distance sensors (see detail pages about the sensors number and choice)
   - line 106 to 107 : the list of your Wifi access points and their passwords (yes the robot is able to roam between multiple APs, should you use it within a large playground)
   - lines 221 to 228 : le pin numbers for the servos control. Yes I could have made it cleaner... Anyway it is the default pins proposed by the robot shield.
3. That's it, you can now compile and upload the Arduino.
### Server software
1. Download the `ardpilot` and the `node` directory onto your linux server. You'll notice that the ardpilot server forks the node.js server upon startup, and kills it when stopping. It's convenient for debugging, maybe not on a stable system, where an external node.js server can fit better. Up to you to adapt 😉 
2. Be sure you keep the 5 configuration files at the "ardpilot" directory level. Of course you'll have to update them for your particular need, we'll see that later. I provided samples here so that you can try and test the system straight away.
3. In the `src` directory, create a symbolic link (or make a copy) to the `grammar.h` file from `z_ardpilot` directory, and name it `ardpilot_grammar.h`. This file describes the communication protocol between all parties, it's safe to keep it unique.
4. Edit the `ardpilot.c`  file and update the following : 
   - line 55 : the port number the robot will connect to (see step 2 / line 55 above)
   - line 855 (beginning of main.c) : update the path to the node.js and index.js files
   - line 912 : update (if you wish) the path to the log file
5. Edit the `read_config.c` file and update the following : 
   - line 14 and below : the path and names of the config files (the ones mentioned at step 1 above)
   - line 51 : the Appartement table represents your playground, divided in squares of 10*10 cm. So once you have described it in the `plan.csv`, update here its dimensions so that the data fits in.
6. Create the `obj` and `bin` directories at the same level than `src` (otherwise adapt the Makefile) ; update the project root directory in the Makefile, and make... This takes less than 1 mn on a Raspberry Pi model B+.
### Node.js config
### Browser client page
### Calibration and parameter files





< explain where to install what. Highlight necessary changes such as wifi APs. The plan. The wifi matrices. The js widget libraries, the arduino libraries >