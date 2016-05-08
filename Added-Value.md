This project successfully implements a way for two PCs to communicate over a distance.  Our project is capable of sending 100 bits/second in 512 bit packets.  We tested the laser transmission at a distance of 24 inches. The system should work over greater distances if the laser can be properly aimed.  This page briefly describes how we competed this project, for more detail about how the project works, see the [Project Description](https://github.com/alan4186/laser-serial-port/wiki/Project-Description).

## The software
This project does not use any sample or base code on the transmitter or receiver side.  All of the Arduino code here is code we wrote.  

## The Protocol
The protocol for our serial port was based of the custom protocol we defined in our IR Remote project.  We designed this protocol based on some background research about other protocols used to send data with light.

## The Circuit
The receiver circuit in this project was designed using only my ECE 304 notes.  Using prior knowledge from ECE 304 about the different types of opamp circuits (differentiator, inverter, summing and comparator) I designed the receiver circuit to combines several different types of opamp circuits in a new way.

## Other Advantages
Our design has a few advantages over other interfaces such as SPI or I2C.

### One Wire Communication
This project only requires one input for the receiver and one output for the transmitter, saving GPIO pins for other sensors or communication.

### One Way Communication
This system guarantees that only one way communication is possible.  This system is perfect if you want to isolate the transmitter PC from the receiver PC, for example if your transmitter is functioning as a certificate authority, this system can be used to download keys to client PCs without worrying about connecting your CA to a larger network.


## Relevant Sources
Singh, G. (2013, September 8). NEC Protocol IR (Infrared) Remote Control With a Microcontroller. Retrieved April 21, 2016, from http://www.circuitvalley.com/2013/09/nec-protocol-ir-infrared-remote-control.html  
    A site we found helpful when defining our protocol.