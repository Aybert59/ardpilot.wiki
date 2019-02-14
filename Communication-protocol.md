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
- Message format : 
image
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
