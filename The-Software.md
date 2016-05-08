There are two different pieces of software for this project. The first piece should be uploaded to the transmitter Arduino, it accepts messages from the serial monitor and sends them to the receiver through the laser.  The second piece should be uploaded to the receiver and parses the data read from digital pin 2 on the Arduino and sends it to the serial monitor on the receiver PC.  Both parts of the software are described in detail below.

## Transmitter Software

## Receiver Software
The receiver software works by reading the state of the digital input at the top of every loop.  
```c
d = char(digitalRead(inp));
```

The main if statement in the loop checks to see if a message is currently being received, that is, `msgCounter` is less than the length of the message (64 *8).  If a message is being received, the state of the digital pin is added to the message array.  If no message is being received, the first nested if statement, `if(newMsg)` checks if the message has been printed already and prints it if it has not.  The second nested if statement, `if(endHandshake(d))` checks if a message is about to be sent by listening for the handshake sequence.  

```c
  if(msgCounter < 64*8) {
    msg[msgCounter] = d;
    ++msgCounter;
    newMsg = true;
  }else {
    if(newMsg) {
      printMsg();
      newMsg = false;
    }
    if(endHandshake(d)){
      msgCounter =0;
    }
  }
```

Finally, the loop is delayed for 10ms so the Arduino does not outpace the the 100 bit/s transmission.
```c
delay(10);
```