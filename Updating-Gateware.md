Gateware updates are announced on the [Google Groups](http://www.hermeslite.com) discussion forum.

Currently the Hermes-Lite 2 gateware can be updated with either
- Ethernet
- an Altera USB Blaster
- a Raspberry PI

## Ethernet

Gateware update via Ethernet is available only if the board has already gateware version 412 (20190412) or later. If the board was never programmed before, the initial gateware programming has to be done with one of the other methods below.

[SparkSDR](http://www.ihopper.org/radio/) or [OpenHPSDR Protocol 1 Programmers](https://github.com/TAPR/OpenHPSDR-Protocol1-Programmers) are used to update the gateware over Ethernet. The gateware format needed is the *raw binary format* (`.rbf` file). For example, most current users will need the hl2b5up_main.rbf file.

For the OpenHPSDR Programmers you can use one of the [pre-compiled executables](https://github.com/TAPR/OpenHPSDR-Protocol1-Programmers/releases) (HPSDRProgrammer_V2_nopcap) or compile the programmer from the source code on GitHub. Note that the HPSDR**Programmer** not the HPSDR*Bootloader* is needed.

If you can connect and use the radio via Ethernet then the SWs above will also be able to update its gateware. Updating over WiFi is not recommended but should work over a good connection, If programming fails *do not power the radio down*, just keep retrying without leaving the programming software.

In the unlikely event that a programming session fails, the radio will need to be re-programmed using the USB Blaster or Raspberry Pi methods described below.

## USB Blaster Clone

This [Altera USB Blaster](https://www.ebay.com/itm/altera-Mini-Usb-Blaster-Cable-For-CPLD-FPGA-NIOS-JTAG-Altera-Programmer/200943750380) programming cable may be used to update the FPGA gateware. These are available from many sources found if one searches for [Altera USB Blaster](http://lmgtfy.com/?q=altera+usb+blaster). There are a variety of units, but the least expensive ones in the $3 to $7 range work fine. There are some issues with Windows 10 and STM-based models. Please see [this thread](https://groups.google.com/d/msg/hermes-lite/wCY4_vN7t8Y/D5_vkipYGgAJ) and [this thread](https://groups.google.com/d/msg/hermes-lite/g9vzzf84PGQ/g5xdpH5oAgAJ).

If using an Altera USB Blaster or clone with Quartus software to program the Cyclone IV EP4CE22 FPGA, please see the [HL2 Firmware Update]( https://youtu.be/5m2kUmod0yQ ) video. 

A genuine Altera USB Blaster Rev B dates 2004 has been reported to work too as well as later Rev C units.

Quartus Prime Version 14 and above are only compatible with 64 bit Windows. So if you are using 32 Bit windows then you will probably need to choose V13.1. If you do have 64 bit Windows, V18.1 Lite is the highest indicated for Cyclone IV E hardware on Windows. V19.1 Lite is the highest release number indicated for Linux (Windows V19.1 version "available soon"). 

To save disk space and download time, you do not need to download the entire Quartus Prime Suite. Instead, go to "Additional Software" -> "Stand-Alone Software" and get "Quartus Prime Programmer and Tools". 

Linux users will likely need to add the following udev rule (suggest putting it in /etc/udev/rules.d/55-altera-blaster.rules)(also be sure to add your user account to the plugdev group, if it isn't already):
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6001", MODE="0660", SYMLINK+="usbblaster", GROUP="plugdev"

## Raspberry Pi

Please see the [Raspberry Pi Test](Raspberry-Pi-Test-and-Program) page for details on how to program and test a Hermes-Lite 2.0 with only a Raspberry Pi.