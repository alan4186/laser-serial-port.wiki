There are two different pieces of software for this project. The first piece should be uploaded to the transmitter Arduino, it accepts messages from the serial monitor and sends them to the receiver through the laser.  The second piece should be uploaded to the receiver and parses the data read from digital pin 2 on the Arduino and sends it to the serial monitor on the receiver PC.  Both parts of the software are described in detail below.

## Transmitter Software
The transmitter program waits until the serial monitor sends a message.  The transmitter parses the message from a 64 byte character array (the variable `inStr`) into a 512 byte binary character array (the variable `msg`) where each character is either `'\0'` or ''\1'`.  The program uses a nested for loop and a bitshifting statement:

```c
for(int i = 0; i < 64; i++){
  for(int j = 0; j < 8; j++){   
    msg[i*8+j] = !((inStr[i] >> 7-j) & 0x01);
  }
}
```

After the message has been parsed into a binary array, the program sends a handshake sequence, which is just a series of high signals followed by a single low signal.
```c
void handshake(){
  digitalWrite(laserPin, HIGH);
  delay(1000); 
  digitalWrite(laserPin, LOW);
  delay(10);
}
```

Finally the binary array is looped through and sent with the laser using the `sendBits` function:
```c
void sendBits(char* msg){
    for(int i = 0; i < (64*8); i++){
       digitalWrite(laserPin, (int)msg[i]);
       delay(10);  
    }
    digitalWrite(laserPin, LOW);
}
```
For debugging purposes the message is also printed back to the serial monitor of the transmitter PC.

## Receiver Software

### The Main Loop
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

### Printing the Message
The `printMsg()` function bit shifts the 512 binary characters (the variable `msg`) into 64 one byte characters (the variable `parsedMsg`) with a nested for loop and the following statement:  
```c
parsedMsg[i] = parsedMsg[i] | (msg[(8*i) + j] << (7-j));
```

### Detecting Handshakes
The `endHandshake()` function listens for a series of low signals, indicating the laser is on, with a counter.  Once the counter gets high enough, the function listens for a high signal indicating the laser is off and that data is about to be sent.  If the function detects that the laser is off before the counter reaches a threshold, the counter is reset,  preventing data or a misaligned laser from triggering a handshake.  By using a counter in this way, the length of the handshake is easy to change and can be long enough for us to line up the laser at the start of a transmission and still trigger the handshake.

```c
inline boolean endHandshake(int d) {
  if(hsCount < hsThresh){
    if(d == HIGH) { // if laser off
      hsCount = 0;
    } else { // if laser on
      hsCount = hsCount + 1;
    }
  } else {
    if(d == HIGH) { // if laser off
      Serial.println("HANDSHAKE DETECTED!");
      hsCount = 0;
      return true;
    } else { // if laser on
      return false;
    }
    
  }
}
```
The function is inline because the it must execute quickly enough for the Arduino to see the signal during the next 10ms interval, although the Arduino is fast enough that this probably doesn't matter.