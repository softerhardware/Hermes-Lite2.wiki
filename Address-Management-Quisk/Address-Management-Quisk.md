## Introduction

Quisk is a full-featured, Python-based SDR application.

I will show the basics of installing it for use for address management.

My computer currently has Windows 7 on it (still) so I will use that as my host OS.  

These instructions will largely be the same for Mac or Linux with small variations on the installation steps and file/pathname syntax. 

## Install Python

The newest supported Python **for Windows 7** at the time of this writing is available using the following link: [Python 3.8.8](https://www.python.org/downloads/release/python-388/).  I select the 64 bit installer, download it and run it.  I use the Advanced Option 'Add Python to the environment' so I can run it from the command line without having to set the PATH variable.  The Start Menu now has a `Python 3.8 (64 bit)` item I can select.  

The 'Advanced Options' I selected looks like:

[![python advanced options](Address-Management-Python/Capture00.PNG)](Address-Management-Python/Capture00.PNG)

[Click here](Address-Management-Python/Capture01.PNG) to see the versions of Python and Pip that were installed on my PC.

## Install Quisk

The [Quisk Documentation Page](https://james.ahlstrom.name/quisk/docs.html) section 'Windows Initial Installation' contains all the required steps.

[Click here](Address-Management-Python/Capture02.PNG) to see the steps I followed to install Quisk.  Note I used 'notepad' to make a file called 'pipper.bat' to run the commands to install all the required dependencies along with quisk.  Note also there is an error message when upgrading 'pip' itself.  This error message can be safely ignored.

The Quisk Documentation gives several ways to run the 'quisk' code.  

For me, the simplest way to run quisk that worked was to start a command window (Start Menu -> "command prompt" -> Enter)  then type:

    python -m quisk

The Quisk Documentation gives some hints as to where the key files are installed.  Following that guidance, 
  * Quisk Executable: 'C:\Users\Shaq\AppData\Roaming\Python\Python38\Scripts\quisk.exe'
  * Quisk Code: 'C:\Users\Shaq\AppData\Roaming\Python\Python38\site-packages\quisk\quisk.py'

Substitute your Windows login name for 'Shaq', that's the name of my ham shack computer (cute, eh?).

There are ways to run these files via shortcuts and/or file associations, but these are beyond the scope of this guide.

## Setting up Quisk with HL2 

[This YouTube video](https://www.youtube.com/watch?v=1pPbQplSBoo) goes through all the steps needed to configure Quisk with HL2, including filter settings.  [This YouTube video](https://www.youtube.com/watch?v=mEUiqmx37L8) goes through all the steps needed to adjust TX bias.  This should not be necessary for factory-assembled units.

## Address Management with Quisk

The address management information can be modified using Quisk by using the Config button to bring up the configuration screen.  It has tabs for each radio you have defined.  In my case I have defined a radio I called 'HL2' so I click on this tab.  The following is what I see:

[![quisk hl2 options](Address-Management-Python/Capture04.PNG)](Address-Management-Python/Capture04.PNG)

We can see in the title bar that it reports the HL2 is using MAC address '00:1c:c0:a2:13:dd', code version 72, board ID 6, and IP address '192.168.1.30'.  The front panel LEDs indicate I am using DCHP, which is correct.  

We can see the Hardware tab of the Config screen allows us to store MAC and/or IP addresses in EEPROM, and allows us to set the flags to enable their use.  My configuration shows none of these are set because I am defaulting to DHCP address management.