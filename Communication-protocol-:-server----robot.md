< work in progress >

## Challenge
As many information will go back and forth between the robot and the server, as well between the server and the display interface, a comprehensive communication protocol has to be designed.

## Elements of consideration
- The Wifi chip is capable of half-duplex only. So you cannot receive a message on the Arduino while it is transmitting. Keeping the messages as short as possible will limit risks of collisions. 
- The Wifi chip and the Arduino serial interface have a 64 bytes buffer size. This is the limit for our messages, larger information will have to be managed in chunks.
## Choice
The main characteristics of the protocol are : 
- compact : for the sake of reactivity, messages are kept as short as possible (binary data will be preferred to text)
- no acknowledgement : to keep everything simple, I did not implement message acknowledgement protocol, nor send/retries mechanism. I miss it sometimes. We sometimes find delays in the code, in order to prevent collisions.
- One topic per message : each message manages only one topic. It can be a command order from the server to the robot, with its arguments, or an information from the robot to the server, again with its arguments.
- Message format : 
Two versions of the protocol are in use, depending on the subject topic : 
![protocol description](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/Protocole.PNG)
1. The first byte of the message represents the topic. All the topics are listed in the `z_ardpilot/grammar.h` under the "controls" section. By convention "Oxff" represents the "NULL" command. "0x00" cannot be used (see below) and "0x0d" (\\n) generates a bug in the communication interface, so shouldn't be used either.
2. The last byte of the message is '\0'. It eases message and parameters management, but makes it impossible to use '0' as a value in a parameter of the message. Take care to manage that when parameters are binary values.
3. In the V1 protocol, the second byte is sequence order counter. It helps managing messages in asynchronous mode. However due to the complexity of this I feel I'll abandon this feature.
4. all the other bytes express the parameters, in a format depending on the topic. For some topics needing high density I use binary data, for some other I use text.


## Implementation
### hardware setup
expliquer shield, cablage natif. si esp8266 par exemple cabler sur ports série. Attention donc quand upload image. 
### Arduino code
### Server code
### Interface
## Usage
## Bugs and points of attention
## Backlog
- implement message acknowledgement and retry protocol.
