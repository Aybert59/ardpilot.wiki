## Challenge
As many information will go back and forth between the robot and the server, as well between the server and the display interface, a comprehensive communication protocol has to be designed.

## Elements of consideration
- The Wifi chip is capable of half-duplex only. So you cannot receive a message on the Arduino while it is transmitting. Keeping the messages as short as possible will limit risks of collisions. 
- The Wifi chip and the Arduino serial interface have a 64 bytes buffer size. This is the limit for our messages, larger information will have to be managed in chunks.
## Choice
The main characteristics of the protocol are : 
- compact : for the sake of reactivity, messages are kept as short as possible (binary data will be preferred to text)
- no acknowledgement : to keep everything simple, I did not implement message acknowledgement protocol, nor send/retries mechanism. I miss it sometimes. As a workaround we sometimes find delays in the code, in order to prevent collisions.
- One topic per message : each message manages only one topic. It can be a command order from the server to the robot, with its arguments, or an information from the robot to the server, again with its arguments.
- Message format : 
Two versions of the protocol are in use, depending on the subject topic : 
![protocol description](https://github.com/Aybert59/ardpilot/blob/master/ardpilot/images/Protocole.PNG)
1. The first byte of the message represents the topic. All the topics are listed in the `z_ardpilot/grammar.h` under the "controls" section. By convention "Oxff" represents the "NULL" command. "0x00" cannot be used (see below) and "0x0d" (\\n) generates a bug in the communication interface, so shouldn't be used either.
2. The last byte of the message is '\0'. It eases message and parameters management, but makes it impossible to use '0' as a value in a parameter of the message. A "write binary" function has been introduced recently in order to handle zeros.
3. In the V1 protocol, the second byte is sequence order counter. It helps managing messages in asynchronous mode. However due to the complexity of this this feature is being abandonned.
4. all the other bytes express the parameters, in a format depending on the topic. For some topics needing high density binary data is used, for some other it's just text.


## Implementation
### hardware setup
If you use a standard Arduino shield like mine you don't really have to bother, of course. But it's expensive. Here's below the schema for an ESP8266 I had the opportunity to test, that highlights some important considerations (thank you Harsh Mangukiya - interesting details [here](https://create.arduino.cc/projecthub/harshmangukiya/how-to-program-esp8266-with-arduino-uno-efb05f) ) : 

![](https://hackster.imgix.net/uploads/attachments/351010/programing_esp8266_with_arduino_p2aPOpUDTC.png?auto=compress%2Cformat&w=680&h=510&fit=max)

- the ESP8266 really needs its own voltage regulator. Reading the notice we discover that during some operations, it can pull up to 200 mA from the power source. This level can really pump up all that is needed for the arduino ... and make it reboot unexpectedly, if you plug it directly to the 3.3V pin from the arduino
- you'll have to add a button to power the ESP8266 down - or just disconnect it from the serial interface - whenever you want to flash your code to the arduino

### Arduino code
For the sake of simplicity, two buffers are allocated globally and permanently in the Arduino sketch ; one contains the input (messages received from the server), the other contains the output (what you send from the robot to the server)
```
char ibuffer[64];
char obuffer[64];
```

**1. Sending a message to the server :** 

Sending a message can be done anywhere in the code, by preparing `obuffer` and calling `wifi_write` to flush it over the air. Here is an example where the robot informs the server of the position of the base servo in the turret (in order to update the widget in the display interface) : 

```
obuffer[0] = C_SR1;                 // C_SR1 is the topic code for this servo`
obuffer[1] = sequence;              // send back to the server the sequence number received previously, for it to match the answer with the order it sent
itoa (position, &(obuffer[2]), 10); // 'position' being the current angle we just moved the servo to
wifi_write();
```
You notice here that we could shorten the message by using binary data instead of text... but it saves only two bytes at maximum, is it worth ?

**2. Receiving a message from the server :** 

In the `loop` function, the wifi input is polled at each iteration. Should a new message be present, it is stored in `ibuffer` in order to be decrypted by a function present in `d_ardpilot_commandes.ino`.
```
len = wifi_read ();          // this function places any input in ibuffer
if (len > 0) {    
      manage_command (len);
}
```
This function is quite simple, calling the appropriate handler upon the first byte of the input buffer (the topic) : 
```
  cmd = ibuffer[0];
  sequence = ibuffer[1];
  
  switch (cmd) {                       // could be more efficient to use a table of functions ?  
  
  ...
    
  case C_SR1:
  case C_SR2:                          // if the topic is the turret servos
  
    cap = atoi (&(ibuffer[1]));        // read the parameter (the angle to set it to)
    set_servo (cmd, sequence, cap);    // call the handler
     
    break;

  ...
  }
```
Adding a new topic is quite simple on the robot side : just declare this topic in `grammar.h`, and add a case in the `manage_command` function.

### Server code

A Unix socket is opened at the beginning of the program, through the `open_ard_socket` function. Its file descriptor is stored in a global variable `ardfd`. The program will hold and wait for the robot to connect to it, before starting operations.

Initially the socket is put in asynchronous mode, any data incoming will trigger the `read_handler` function. For convenience it is possible to switch it to blocking mode by calling `ard_block_mode`, and back to non blocking with `ard_async_mode`.

**1. Sending a message to the robot :** 

Sending a message is quite simple and can be done from anywhere in the code, by calling `write_ard`, as we can see in the below simple example. Keep in mind there is no guarantee for delivery...
```
void check_free_mem (unsigned char sequence)
{
    char message[4];
    extern int ardfd;
    
    message[0] = C_MEM;          // this topic requests the robot to send its available memory - for sanity check
    message[1] = sequence;
    message[2] = '\0';           // V0 protocol - will be deprecated
    write_ard (ardfd, message);
}
```
**2. Receiving a message from the robot (asynchronous - the default) :** 

The socket to the robot is open in asynchronous mode, within the `open_ard_socket` function. Then, in the `main` function, an i/o handler `read_handler` is activated through the following :
```
io_action.sa_handler = (__sighandler_t)read_handler;
sigemptyset (&io_action.sa_mask);
io_action.sa_flags = SA_SIGINFO|SA_NODEFER;
sigaction (SIGIO, &io_action, NULL);
```
This handler just sorts out which file descriptor has generated the i/o signal, and then calls the proper i/o manager. For data coming from the robot, `read_ard` is called, which in turn calls `interpret_ard` to interpret the message topic and action the proper activity.

**3. Receiving a message from the robot (blocking mode) :** 

It can sometimes be convenient to place a blocking read, when we are running a sequence of uninterruptible operations. This usage should be limited however, as the whole system gets frozen waiting for that.
After calling `ard_block_mode ()`, a traditional `read()` allows to wait for data, and fetch them. Don't forget to call `ard_async_mode ()` to get back to asynchronous, for smoother operations.

## Usage

This communication protocol is fundamental to proper operations. Any change should be tested carefully, in order to avoid any misbehavior (most frequently : loss of message).
As, anyway, messages can be lost - and are lost sometimes - all commands should be stateless, as far as possible.

## Bugs and points of attention

- There is no flow control. Thus messages from and to the robot can collide.
- once a message has been sent from one side to the other, it takes some time to manage it. Sending a second massage just after is often ignored
- delay and sleep are your friends while debugging communication

## Backlog
- implement message acknowledgement and retry protocol.
