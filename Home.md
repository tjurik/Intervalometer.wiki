# Introduction
An Intervalometer is a device that allows automatic control of a camera - mostly for time-lapse photography.  

This project allows the usual settings as well as the following:
- setting for days of the week (turn on or off for any given week day)
- allow photos for specific period in the day

We're testing this project with an Uno and a Nikon 5100.  

# Functionality
- Set interval between exposures
- Set length of shutter/exposure
- Set number of exposures per interval
- Turn on or off for each day of week
- Allow exposures for specific time period in a day

# Supported Boards/chips
* Adafruit Feather M0 (ARM Cortex-M0 (ARDUINO_SAMD_FEATHER_M0))
* Uno (ATmega328)

# Building 
I ordered [this MC-DC2 Remote Shutter Release for Nikon from Amazon](https://www.amazon.com/gp/product/B00MCA191K/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1) 

![](https://images-na.ssl-images-amazon.com/images/I/61CbGKU0XvL._SL1500_.jpg)

When I took it apart I figured out the following connections/wiring:
White: Ground
Yellow: Focus
Red: Shutter
This was confirmed on other sites

## Schematics
Make the following circuit for each camera pin connection (focus and shutter)  ([Stack Exchange electronics question](http://electronics.stackexchange.com/questions/118334/can-i-use-a-transistor-as-a-switch-to-close-a-pin-to-gnd))

![Camera connection schematic](http://i.stack.imgur.com/xX3wy.png)

This one shows both pins with the resistors needed

![](https://cdn.instructables.com/FHM/Y4T1/G2HE08F3/FHMY4T1G2HE08F3.MEDIUM.jpg)

Note on using transistors vs optocouplers to protect camera and arduino:

Various sources on the internets suggest either an optocoupler or NPN transistors to control the circuit/connection of the shutter and focus pins.  

The following indicate an NPN is sufficient:

http://www.instructables.com/id/Nikon-D90-MC-DC2-Remote-Shutter-Hack/?ALLSTEPS

http://electronics.stackexchange.com/questions/118334/can-i-use-a-transistor-as-a-switch-to-close-a-pin-to-gnd

## Materials list
- Supported Arduino
- NPN transistor (2)
- Resistors (4)
- Real time clock (optional)
- Wire/connector for camera pins



# Other Resources

http://www.hdrlabs.com/occ/hardware.html

https://scribblesandsnaps.com/2015/02/22/build-a-raspberry-pi-based-cable-shutter-release-for-sony-cameras/

![](https://scribblesandsnaps.files.wordpress.com/2015/02/transistor_switch_schematics.png?w=605)

![](https://scribblesandsnaps.files.wordpress.com/2015/02/transistor_switch_bb2.png?w=605&h=551)

This one shows a circuit with an optocoupler

http://www.martyncurrey.com/activating-the-shutter-release/

Pin out

http://www.doc-diy.net/photo/remote_pinout/

Optocoupler circuit

http://www.martyncurrey.com/activating-the-shutter-release/

RTC Code help

http://playground.arduino.cc/Main/DS1302

https://learn.adafruit.com/ds1307-real-time-clock-breakout-board-kit/understanding-the-code


