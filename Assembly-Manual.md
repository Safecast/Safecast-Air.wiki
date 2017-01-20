## Safecast-Air Kit Assembly Instructions, Version 1 (January, 2017)

# Table of Contents

[Introduction](#introduction)  
[Tools You'll Need](#tools-youll-need)  
[Parts List](#parts-list)  
[Electronics Assembly](#electronics-assembly)  
[Hardware and Mounting Instructions](#hardware-and-mounting-instructions)  
[Next Steps](#next-steps)  

# Introduction

This manual provides instructions for assembling the [Safecast-Air Quality Monitoring Station kit](https://shop.kithub.cc/products/safecast-air-quality-monitoring-kit-beta-version).

We're happy to be able to deliver this high-performance air quality monitor with GPS logging and memory, which is currently being field-tested by Safecast volunteers.

These instructions cover both versions of the kit. 

The Assembly Required version involves three phases: setting up the build environment, electronics assembly, and mounting the hardware. This kit requires approximately two to four hours to complete.

The Some Assembly Required version comes with a pre-soldered printed circuit board (PCB) that powers on. Assembly involves setting up the build environment and mounting the electronics in the Serpac case. The estimated build time for this version of the kit is one hour.

You can purchase a kit at [KitHub.cc](https://shop.kithub.cc/collections/environmental-monitoring-kits/products/safecast-air-quality-monitoring-kit-beta-version).

If you have the Some Assembly Required, pre-soldered kit, you can skip the Electronics Assembly section of the instructions.

## Tools You'll Need

* Soldering iron or gun (for soldering, if applicable)
* Solder 60/40 (for soldering, if applicable)
* Tweezers (for soldering, if applicable)
* Screwdriver (small Phillips-head/plus)
* Needle-nosed pliers
* Nippers (for cutting component leads)

## Parts List

* 22 Ohm resistor (SM0805)
* 10K resistor (SM0805)
* 20k resistor (SM0805)
* 12k resistor (SM0805)
* 4.7k resistor (select via I2C requirements)
* 0.1uf ceram. cap. (SMO805)
* Shrouded header, 5x2
* 2x2 pin array
* Breakaway header, male pins, 36 pos
* Screw terminal block, 2-pos
* 6-pin JST XH connector
* Switch, 4-direction with center push
* Slide switch
* 9 pos female header
* Adafruit Ultimate GPS Breakout
* XBEE or RN-XV WiFly
* 2mm 10pin XBee Socket
* 8 pos female header
* Monochrome 1.3” 128x64 OLED graphic display
* OpenLog
* 3.3V, 600mA step down voltage regulator
* Teensy 3.2
* Teensy header
* 14 pos female header
* 5 pos female header
* 7 pos female header
* Resistor array, isolated
* Schmitt buffer
* [Adafruit temperature humidity breakout](https://cdn-shop.adafruit.com/product-files/2857/Sensirion_Humidity_SHT3x_Datasheet_digital-767294.pdf)
* P-Channel MOSFET (SOT-323)
* PCB with surface mounts
* Custom Cables for the OPC-N2 (Particle counter)
* Spacers (3/16" diameter, 7/16" length, female-female with 2-56 thread).
* Screws (2-56 pan head phillips machine screw 3/16" length
* Backup battery for GPS real-time clock
* OPC-N2 (Particulate Sensor)
* Serpac Case
* Template for drilling holes in case
* 5v USB Power Adapter
* USB cable to our circuit board for Arduino programming
* SD card for OpenLog

## Electronics Assembly

The first step is to assemble the electronic components. To accomplish this, follow the SafeCast Electronics Assembly Instructions. _Note that you should begin with the [Joystick Input](http://safecast.github.io/Safecast-Air/particulate_only/v4_pcb_2.html) section, as we’ve already completed the previous steps for you_.

[SafeCast Electronics Assembly Instructions](http://safecast.github.io/Safecast-Air/particulate_only/)

## Hardware and Mounting Instructions

After assembling the electronic components, you will need to [mount the Safecast-Air parts into the Serpac case](https://github.com/tarabrown/Safecast-Air/blob/master/hardware/SafecastAirMountingDrillingInstructions.pdf).  

## Next Steps

Now you’re ready to use your Safecast-Air! For operating instructions, see the [Operations Manual](https://github.com/Safecast/Safecast-Air/wiki/Operations-Manual).