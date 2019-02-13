This picture gives a first understanding of the whole system : 

![Architecture overview](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/ardpilot.jpg)

A server, running on a linux box (a RaspberryPi is largely sufficient) is the central intelligence for driving the robot. It is developed in C and presented in the code section under the `ardpilot/src` directory.

The interface to control everything is developed as a web page, for the ease of development and portability. It connects to the above server through a small node.js server, spawned by the application server. Yes I know, this is not best practice.

The application server discusses over the network with the Arduino robot, itself connected through WIFI. I initially tried to use 27MHz radio system, it's cheaper but more complex to tune, I abandoned quite quickly.

In summary, we can describe the linux server as the brain, the Arduino manages motor skills and reflexes. 