Welcome to the PTApp wiki!

The PTApp is designed to be the solution to programming my Dead Rail Protothrottle Receiver using an Android Phone or Tablet.  Although it looks similar to my PC App Programmer, I've made some small changes to make it a bit more user friendly.

I've also added a way to program the Protothrottle itself. Or I will, it's not in the code yet, but the PT does have and option to read and write all of the configuration slots so I intend to put that in.

This code is all python, written using the Beeware/Briefcase setup. Some java classes to access the Android parts of the code, specifically the USB/Serial port setup are required.

To use this you will have to have a fairly new phone, Android 12 or better and it must have an OTG (host) port so that you can hook up a usb cable to an Xbee 'dongle'.  I use the waveshare UART Communication Board XBee USB Adapter, you can get it on Amazon and a fresh Xbee3 from Sparkfun.

You also need the Xbee configure program, XCTU which is free from digi as you need to set a few parameters in the Xbee for it to work with the Protothrottle.

First, make sure the firmware in the Xbee is updated to the latest Digi Xbee3 802.15.4 TH, version 2014 at minimum. Often Xbees ship with the Digimesh firmware, this will not work with the Protothrottle.

From top to bottom in the configuration window:
Set the Network PAN ID to 225.
Enter a NI node identifier, this can be an ascii string but I always assign a 4 digit number such as 2312 but this is arbitrary.
For the MY 16 bit source address I use the 4 digit number I used as a NI, but they are not linked, just makes things easier to remember. However you do need a valid number address here, don't use zero.
Set AP API Enable to API Mode Without Escapes[1]
Set the BD UART Baud rate to 38400
Leave everything else at defaults.






