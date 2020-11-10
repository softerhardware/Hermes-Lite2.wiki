The Fan PWM output of the Hermes-Lite can be re-purposed to provide a DC voltage which represents the current transmission band. The output circuitry of the Fan PWM has also been re-purposed to provide a filtered DC voltage. 

![](pictures/BVCircuit.jpg) 

Two additional resistors have been added to the circuit and C4 has been increased in value. The original circuit layout has been utilised but one output pad needs to be cut. This can be done with a sharp blade carefully scraped across the track.

![](pictures/BVCutTrack.jpg)

The position of C4 has moved and its original pads are now used for R18. R19 straddles the new cut track and C4 is placed across the output pads, after R19.

![](pictures/BVBackPlane.jpg)

The pick-up point for the Band Volts PWM is on Pin 4 of DB1 and Pin 20 supplies the 3v3 which is connected to VSUP on the end plate.

![](pictures/BVConnect.jpg)

The output voltage for a particular band is given in the the following table, with the actual recorded output from the prototype:

|   Band   | Level(mV) | Actual |
|----------|-----------|--------|
| 1.8 MHz  |    230    |   270  |
| 3.8 MHz  |    460    |   502  |
| 5.0 MHz  |    690    |   720  |
| 7.0 MHz  |    920    |   958  |
| 10.0 MHz |   1150    |  1183  |
| 14.0 MHz |   1380    |  1402  |
| 18.0 MHz |   1610    |  1620  |
| 21.0 MHz |   1840    |  1836  |
| 24.0 MHz |   2070    |  2048  |
| 28.0 MHz |   2300    |  2257  |

