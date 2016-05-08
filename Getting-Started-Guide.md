## Build Circuit
To use the laser serial port you must first build the appropriate circuits.  The sections below detail the construction of the transmitter and receiver circuit

### Transmitter circuit
The transmitter circuit is trivial.  Simply connect a laser diode to pins 13 and GND on the arduino as shown in the picture below.  Make sure the Transmitter arduino is connected to a PC so a message can be sent with the Serial Monitor.

<img src=https://github.com/alan4186/laser-serial-port/blob/master/wiki_images/transmitter.jpg width="512" height="384" />


### Receiver Circuit
The receiver circuit is more complicated and requires a breadboard as well as positive and negative 5v power supplies.  For our power supplies we used a NI Elvis board with a Variable Power Supply.  The receiver circuit schematic is shown below.  The voltage sources on the right that are not connected to other nets are used to simulate noise and can be ignored when building the real circuit.

<img src=https://github.com/alan4186/laser-serial-port/blob/master/wiki_images/schematic.png width="1427" height="584" />

Once the circuit is constructed and the Positive and negative power supplies are connected, you can connect the Arduino to a PC with a USB cable so it may send the received message to the Serial Monitor of the receiving PC.  A picture of the completed receiver circuit is shown below:

<img src=https://github.com/alan4186/laser-serial-port/blob/master/wiki_images/reciever-top-rotated.jpg width="512" height="384" />

## Aim Laser
This part is simple: point the laser at the target CDS cell.  The receiver will not work if you shine the laser on the reference CDS cell.  Because the CDS cell is small, we taped down the receiver so it could not move.  The transmitter needed to be proper up so it could not be taped down.  Doing the demo the transmitter is moved when we bump the table and the laser is off target.  if the laser is not directly on the CDS cell the receiver will not work.

## Transmit Data
Before you can transmit data, you must program each Arduino with the appropriate software (either the transmitter or receiver software).  Once both Arduinos have been programed you can type a message up to 64 characters long in the Serial Monitor of the transmitter Arduino.  Make sure the Serial Monitor is open on the receiving PC so that the message can be displayed.