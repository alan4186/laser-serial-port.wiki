# Project Description

This project connects two PCs with a 1 way serial connection.  A laser is used to transmit data from a source PC to the Destination PC.  One transmitter Arduino is used to parse a message from the source PC and output formatted data packets through the laser.  A receiver Arduino is connected to the laser receiver circuit and interprets the packets and sends the message to the destination PC via the USB serial port.


# The Circuit

The transmitter circuit consists of a laser diode connected to pin 13 and GND on an arduino.  The laser diode has a resistance of several Mega-ohms so no current limiting resistor is needed.  The receiver circuit is significantly more complicated and uses two CDS cells, one for a reference and one to sense the laser, as well as several op amps to convert the analog signal into a digital one.

## Circuit Simulation

The receiver circuit was designed and simulated in LTSpice before any components were bought.  The simulations included random noise representing shifts in ambient light levels.  The noise is higher frequency than shifts in ambient light, while this is less accurate it was more convenient to simulate. 


# The Protocol

