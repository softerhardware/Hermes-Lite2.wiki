

# Software

For basic operation, the Hermes-Lite 2.0 is compatible with all software supporting the openHPSDR protocol 1; a specific configuration may be needed to enable the PA output and use the companion filter board. Please refer to the following chapters for detailed instructions.

[Quisk](http://james.ahlstrom.name/quisk/) and [SparkSDR](http://www.ihopper.org/radio/) have additional support for the Hermes-Lite, such as setting the PA bias, and are recommended.

## Quisk Setup

Please see the [HL2 Quisk Setup](https://youtu.be/1pPbQplSBoo) video.

## PowerSDR

Please see the [HL2 PowerSDR Setup](https://youtu.be/97UZi8qYAKM) video.

# Calibration

The Hermes-Lite must have the proper bias current set for the PA. This is done at the factory. If you wish to reset this, please use [Quisk](http://james.ahlstrom.name/quisk), [SparkSDR](http://www.ihopper.org/radio) or this [simple standalone program](http://james.ahlstrom.name/hl2setup/). Please see the [HL2 Quisk PA Bias](https://youtu.be/mEUiqmx37L8) video for more details.

The forward and reverse power sense uses a default profile. For best accuracy, calibrate the power meter against a known reference with repeated readings. In Quisk this is under Config->Your Radio->Hardware->Power meter calibration. A similar calibration table can be made and/or used in Spark SDR.
