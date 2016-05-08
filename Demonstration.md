# [VIDEO](https://www.youtube.com/watch?v=XadZL2ikV-g&feature=youtu.be)
The Header is the link.
During the video you can see that one of the sent messages did not go through. 
This was due to the fact that the laser had moved off of the target photocell slightly
and the handshake signal was not detected. Here are images showing the transmitter 
and receiver Serial monitor outputs:
***
![Transmitter monitor](http://s32.postimg.org/osr9dy56s/019.jpg)
   Transmitter Monitor
***
![Receiver Monitor](http://s32.postimg.org/yc0y7esp0/020.jpg)
   Receiver Monitor
***
Looking at the Transmitter input(top) we can see that two of the input strings did not make it through to the receiver(bottom).  The last input string sent, "SHARK", was sent after we were done recording the demo. It did not make it through because the path between the laser and the photocell was obstructed. The second input "The quiick brown fox jumped over the laxy brown dog." did not make it through because the laser had moved slightly off of the photocell. Around the 2:45-2:55 mark in the video, you can see this message being sent.  If you look closely, you can see two red dots from the laser near the target photocell. This is due to the fact that the laser had moved slightly off of the photocell, and was partially shining on one of the wires coming from the circuit as well. This caused the light intensity to not be bright enough for the receiver circuit to notice the handshake signal, and the message never made it through. 