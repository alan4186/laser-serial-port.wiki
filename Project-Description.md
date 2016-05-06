# Project Description

This project connects two PCs with a 1 way serial connection.  A laser is used to transmit data from a source PC to the Destination PC.  One transmitter Arduino is used to parse a message from the source PC and output formatted data packets through the laser.  A receiver Arduino is connected to the laser receiver circuit and interprets the packets and sends the message to the destination PC via the USB serial port.


# The Circuit

The transmitter circuit consists solely of a laser diode connected to pin 13 and GND on an arduino.  The laser diode has a resistance of several Mega-ohms so no current limiting resistor is needed.  The receiver circuit is significantly more complicated and uses two CDS cells, one for a reference and one to sense the laser, as well as several op amps to convert the analog signal into a digital one.

## Circuit Simulation

The receiver circuit was designed and simulated in LTSpice before any components were bought.  The simulations included random noise representing shifts in ambient light levels.  The noise is higher frequency than shifts in ambient light, while this is less accurate it was more convenient to simulate. The results of the simulation can be seen in the plot below.


SIMULATION PICTURE


Each line in the plot represents a voltage of a signal.  The signals in the plot correspond to signals labeled in the schematic.  These voltages are summarized in the table below:

| Signal Name | Signal Description                                                                                                                   |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------|
| vsig        | The voltage measured from the voltage divider with the target CDS cell (the CDS cell the laser hits)                                 |
| reflow      | The voltage measured from the voltage divider with the reference CDS cell (the CDS cell to detect ambient light)                     |
| ref high    | The voltage measured from the voltage divider made of two 1K ohm resistors, one resistor represents a CDS cell saturated with light. |
| digitalout  | The voltage measured from the output of the comparator opamp after a diode.                                                          |

# The Protocol




# The Software