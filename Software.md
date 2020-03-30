For basic operation, the Hermes-Lite 2.0 is compatible with all software supporting the openHPSDR protocol 1; a specific configuration may be needed to enable the PA output and use the companion filter board. Please refer to the following chapters for detailed instructions.

Software with Hermes-Lite specific support:

 * [Quisk](http://james.ahlstrom.name/quisk/)
 * [SparkSDR](http://www.ihopper.org/radio/)
 * [SDR Consle](https://www.sdr-radio.com/console)
 * [linhpsdr](https://github.com/m5evt/linhpsdr)
 * [pihpsdr](https://github.com/dl1ycf/pihpsdr)

## Quisk Setup

Please see the [HL2 Quisk Setup](https://youtu.be/1pPbQplSBoo) video.

### Vector Network Analyzer

If you have a Hermes-Lite 2.0, you can use it as a vector network analyzer by using a special program in the Quisk suite. You must have installed FPGA firmware version 64 or newer. Run the VNA program with **python quisk_vna.py** or use a shortcut. The VNA program will not work with SoftRock or other hardware. The **Help** button explains how to use it, and should get you started. This VNA program enables you to analyze your antennas without additional expense.

A calibration run must be taken before any data can be obtained. The calibrations request a scan of data points every 15 kilohertz from 15 kHz to 36 MHz, or about 2400 points. The calibration data are saved so that the scan frequencies can be changed without needing to perform a new calibration. For any start and end scan frequency the user chooses, these saved calibrations are used with linear interpolation. 

## PowerSDR

Please see the [HL2 PowerSDR Setup](https://youtu.be/97UZi8qYAKM) video. This video captures PowerSDR setup unique to the Hermes-Lite. Once setup, PowerSDR should behave very similar to use with openhpsdr radios. Please refer to other PowerSDR resources for more details on setting up audio, microphones, puresignal, etc. The Hermes-Lite 2.0 is intended to be an internet appliance so all audio must go through the host PC's sound card. Here are some helpful resources:

 * [Setting up TX audio gain](http://www.w1aex.com/anantxgain/anantxgain.html) 
 * [Setting up TX audio gain video](https://www.youtube.com/watch?v=fV_iolSf3OA)
 * [Openhpsdr](http://openhpsdr.org/)
 * [Openhpsdr List](http://openhpsdr.org/reflector.php)
 * [Apache Labs List](https://groups.yahoo.com/neo/groups/apache-labs/conversations/messages)
 * [Apache Labs Community](http://www.apache-labs.com/community)
 * [PureSignal](PureSignal)

# Calibration

The Hermes-Lite must have the proper bias current set for the PA. This is done at the factory. If you wish to reset this, please use [Quisk](http://james.ahlstrom.name/quisk), [SparkSDR](http://www.ihopper.org/radio) or this [simple standalone program](http://james.ahlstrom.name/hl2setup/). Please see the [HL2 Quisk PA Bias](https://youtu.be/mEUiqmx37L8) video for more details.

The forward and reverse power sense uses a default profile. For best accuracy, calibrate the power meter against a known reference with repeated readings. In Quisk this is under Config->Your Radio->Hardware->Power meter calibration. A similar calibration table can be made and/or used in Spark SDR.
