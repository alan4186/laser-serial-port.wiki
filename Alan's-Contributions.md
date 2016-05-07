## Analog to Digital Opamp Circuit
I designed the receiver circuit that converts the analog signal into a digital one while adjusting for ambient light levels.  Because I was the only person in the group that had been in ECE304 (Electronics), I had the most experience with opamp circuits and was able to quickly design a circuit that fit our needs.  
 
## Receiver Code
We both worked together to create the receiver program used to read the state of the CDS cell.  Our contributions to this part of the project were equal.  Both of us were present when this code was written and both of us worked together to implement the decoding of the handshake and data. 

## Protocol
We both worked together to create the protocol used by the transmitter and receiver.  We spent time brainstorming the protocol before buying parts.  Together we determined that a protocol that requires only one laser would be best.  We determined that a long pulse followed by a single low pulse would be the best handshake to indicate the start of a message.