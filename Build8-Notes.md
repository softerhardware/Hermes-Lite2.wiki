This page is for notes and modifications of build8 units.

## TX Transmit Balun

T3 must be hand installed to complete the onboard PA. Two cores have been tested:

 * [B62152A4X30](https://octopart.com/search?q=B62152A4X30)
 * [BN43-202](http://www.kitsandparts.com/toroids.php)

The B62152A4X30 core conducts and there have been problems when using enamel wire with this core. Use wire with high temperature insulation (PFTE/FEP) with this core. Some options are:

 * FEP wire Junkosha AF04B050 (SA)
 * [7*0.2 ptfe wire](https://www.wires.co.uk/acatalog/cu_sp_ptfe.html)
 * [Solid silver wire 22AWG FPE](https://www.ebay.com/p/solid-silver-wire-22-awg-fpe-insulation-teflon-dielectric-500-feet/1740729388?_trksid=p2047675.l2644)


### Transformer Pin-Out

The T3 transformer pin numbers on the schematic and its PCB thru-hole connections location are shown in the following picture:

[![hl2t3pinout](pictures/hl2t3pinout.png)](pictures/hl2t3pinout.png)

Note that the polarity between primary and secondary is not important, pins 4 and 5 on the primary can be swapped as well as pins 1 and 3 on the secondary.

When using the B62152A4X30 core, with a 4-turns winding and 1 turn plus 1 turn on the other winding the transformer windings connections will look like in the following drawing:

[![hl2t3drawing](pictures/hl2t3drawing.png)](pictures/hl2t3drawing.png)

### Kit

The kitted Hermes-Lite 2.0 partial builds include wire with high temperature insulation and the [B62152A4X30](https://octopart.com/search?q=B62152A4X30) core. To complete this, use about *14 to 16cm* of the wire for four turns through the core. Measure the amount of wire you received and budget accordingly. See the picture below. On the bottom side of the core where the wires protrude, you should count three wires looping through the core. On the other side of the core where no wires protrude, you should count four wires looping through the core.

Below is the TX balun with 4 loops showing which holes the wire ends should be soldered to. Note that on the bottom of the core you count *3* turns going from hole to hole.

[![txbalun_b3l](pictures/txbalun_b3l.jpg)](pictures/txbalun_b3l.jpg)

Below is a top view of the TX balun with 4 loops. Note that from this side you count *4* turns going from hole to hole.

[![txbalun_t4l](pictures/txbalun_t4l.jpg)](pictures/txbalun_t4l.jpg)

The two single loops are shown below. First is the left and then the right.

[![txbalun_l1l](pictures/txbalun_l1l.jpg)](pictures/txbalun_l1l.jpg)

[![txbalun_r1l](pictures/txbalun_r1l.jpg)](pictures/txbalun_r1l.jpg)

First the four turn loop is wound, then the two single loops in any order. The TX balun with all loops should be soldered snuggly on to the PCB as seen below.

[![hl2b7](pictures/hl2b7.jpg)](pictures/hl2b7.jpg)


One way to complete the TX balun is to solder the two single loops first to the center power through hole as seen below. These wires should be about *3.5 to 4.5cm* in length each.

[![txbalun1](pictures/txbalun1.jpg)](pictures/txbalun1.jpg)

Next, install the core with the four turn secondary wires going through the two holes farthest from the edge as seen below. One of the primary turns will go up through the left hole of the core, down the right hole and into the right hole of the PCB. The other primary turn will go up through the right hole of the core, down the left hole and into the left hole of the PCB.

[![txbalun2](pictures/txbalun2.jpg)](pictures/txbalun2.jpg)
