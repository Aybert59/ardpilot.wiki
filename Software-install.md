The whole software is logically split in 4 groups, as described below. Downloading all the code to a single directory on a NAS makes it simple to use, when shared between the RaspberryPi (where you compile and run the server software, and node.js) and your favorite desktop (where you use the Arduino IDE, and the client browser). 
### Arduino software
1. You first need to download and install the Wifi library related to the Wifi device you use (here the Wifly library from Seed Studio)
2. Open the `z_ardpilot.ino` files, found under the `z_ardpilot` directory, into your Arduino IDE. Normally you just have the following bunch of lines to adapt, depending on your particular configuration : 
   - lines 56 and 57 : the address and port the server listens to (the one you will compile on the Raspberry Pi)
   - lines 59 and 60 : the addresses of the various I²C devices (let's keep the default ones)
   - line 62 : the pin number for a LED (so useful for debugging), let's keep the default pin #13
   - line 64 to 67 : the pin numbers to control the distance sensors (see detail pages about the sensors number and choice)
   - line 106 to 107 : the list of your Wifi access points and their passwords (yes the robot is able to roam between multiple APs, should you use it within a large playground)
   - lines 221 to 228 : le pin numbers for the servos control. Yes I could have made it cleaner... Anyway it is the default pins proposed by the robot shield.
3. That's it, you can now compile and upload the Arduino.

❗️ Take care to disconnect the Wifi, which is normally connected to the serial interface, while uploading the image - otherwise the image just won't load due to access conflict. On the wifi shield used here, simply press and hold the 'reset' button while the upload is in progress.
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
6. Create the `obj` and `bin` directories at the same level than `src` (otherwise adapt the Makefile); update the project root directory in the Makefile, and make... This takes less than 1 mn on a Raspberry Pi model B+.
### Node.js config
There is nothing to do apart providing an `index.js` file. I picked up a minimal skeleton from the Web (thank you Alexandre) and inserted the necessary code. I would not explain in detail how it works, as mentioned earlier I did not spent time on this part of the code, which I do not master. There is enough literature all around, should you need more info. Some particular facts to keep in mind : 
1. The server is forked and killed by Ardpilot, it is not designed to stay permanent
2. It uses socket.io (which you have to install first, if I remember well)
3. Its main purpose is to interface the front end (a web page) with the application server. It just passes the information back and forth, translating an http protocol to a regular socket. There is currently no intelligence here. (thus you understand it should be easy to port to any other technology).
4. The whole stuff works only in connected mode, I mean the node server connected to the application server, and the browser connected to the node server. Any disconnection leads to instability and failure (don't even refresh the client web page...). And of course it supports only one client at a time (do we need more ?)
5. I'd love to implement multi client and RESTfull APIs. One day maybe...
### Browser client page
Everything is of course within the `index.html` file, heavily using javascript widgets. Again this is not the stuff I'm best at, probably the whole structure can be cleaned up and optimized. 
I use the following libraries
1. [Highcharts](https://www.highcharts.com/) I tested many graphic rendering widgets, it's actually the coolest (and easiest to use) library I found. Not only their widgets are pretty, they are also very rich in functionalities, making them really adapted to experimentation
2. [Socket.io](https://socket.io/) Simple and easy to use sockets for a web page interacting with a server
3. [NoUiSlider](https://refreshless.com/nouislider/) Simple yet pretty sliders
4. [wNumb](https://refreshless.com/wnumb/) Dependency of "clear-default-text"
5. [util-functions and clear-default-text](https://www.yourhtmlsource.com/forms/clearingdefaulttext.html#thejavascript) Very useful functions for managing pretty text input

A bunch of `css` files come along, which I let you change upon your own taste.

The design of the page is more or less responsive, and should work in many browsers. I can testify it works in Chrome for MacOS. I made it work as an app for iPad, long time ago - but did not test recently. I would not bet on it today.
### Calibration and parameter files
A few parameter files are completing the software distribution, that you'll need to adapt for the robot to work in your environment : 
1. `ardpilot.conf` : some configuration parameters, that can be updated and sent over the air to the robot, which will take them into consideration without rebooting. Very useful for tuning sessions.
2. `compas2.csv` : the compas calibration file. You will quickly discover that an electronic compas does not indicates the heading in a linear manner. A calibration is useful, and for convenience you can also fix the virtual north towards the top of your map. Just perform 8 measurements at 0, 45, 90... 135° and interpolate. Take care to perform this measurement far away from your home electrical appliances, as they heavily disturb the magnetic field. Ideally we should have a calibration file per room, at least...
3. `etalonLidar.xlsx` : (not implemented yet) a calibration file to translate the measured distance from the sensor into real distances
4. `matrices_wifi.txt` : see details in the robot location pages (to come). each entry represents a measurement of the Wifi environment, showing the top ten access points in each 4 cardinal direction.
5. `plan.csv` : I use excel for the ease of use. Each cell represents a 10\*10cm square of my appartment (the robot playground). A '\*' represents a wall and will be drawn as such in the web interface. See the detail page (to come) for detailed description.

