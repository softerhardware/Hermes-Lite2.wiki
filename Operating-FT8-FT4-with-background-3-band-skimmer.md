
Here is the setup I'm using to operate FT8/FT4 with Hermes-lite.

The main program is SparkSDR which I run 3 receivers on 40m/20m/15m that matches my fan dipole.  I setup FT8/FT4/JT9/PSK skimmers on each of those three bands.  I then use the 4th receiver as the interface to WSJT-X.  With VB-Audio Cable and rigctl WSJT-X is able to control that receiver to tune any frequency or mode.

![SparkSDR with WSJT-X](https://lh3.googleusercontent.com/pw/ACtC-3fM9VbeffLQ9-wLJ8v0Bpq514nw5ESuX0x-oeZGfylIsb3aATYxmbMRt4oDOuxcAhpUHGeM_zMfTDktWG1z00WojCl4mb56XJBlJZ_z-hMDVdVjbOmQkzdQliwoQSKLuD-qHhW_cMjKBDa-HV_Jb5cC=w1858-h1045-no?authuser=0)

To setup SparkSDR pick the transceiver that will be dedicated to WSJT-X.  Set it to USB, and then open up the configuration by pressing the ... button in the bottom right.  Inside pick The VB-Audio cable for both input and output, then enable Rigctl CAT.  When it's enabled remember the port for WSJT-X.  In this example the port 51111.

Then setup WSJT-X to use the same port 51111 and VB-Audio cable.
![SparkSDR virtual transceiver setup](https://photos.google.com/share/AF1QipNXbc4k8ExJyu6aEVMuuyg4siq0nqKUvWAlJklwreYgp66VJNjYEdlND7k0gNLBdw/photo/AF1QipM6SenkSiFH8aes0iOZT1N3-jpYNN-78vBjL63q?key=Wkc4MWdGaXgwMVVQZVNCOEo5LXgzdTZUZTZjWmdn)

I find it helpful to use [pskreporter](https://pskreporter.info/) to visualize what is happening on the three different bands.

Links to software used:
* [SparkSDR](https://ihopper.org/radio/index.htm)
* [WSJT-X](https://physics.princeton.edu/pulsar/K1JT/wsjtx.html)
* [VB-Cable](https://www.vb-audio.com/Cable/)

