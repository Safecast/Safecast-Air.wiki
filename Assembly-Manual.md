## Safecast Air Kit Assembly Instructions, PCB Version 01.R4, Document Version 1 (Updated April 2017)

# Table of Contents

1. [Introduction](#introduction)  
2. [Tools You'll Need](#tools-youll-need)    
3. [Part 1: Electronics Assembly](#part-1-electronics-assembly) 
    1. [General Recommendations](#general-recommendations)
        1. [Before You Start](#before-you-start) 
        2. [Common Soldering Problems](#common-soldering-problems)
        3. [Solder Flux Residue Cleaning](#solder-flux-residue-cleaning)
    2. [Change Notes](#change-notes)
    3. [Step 1: Sort and Check Parts](#step-1-sort-and-check-parts)
    4. [Main Printed Circuit Board Layout](#main-printed-circuit-board-layout)
    5. [Step 2: Place the Resistor Array and Joystick](#step-2-place-the-resistor-array-and-joystick)
    6. [Step 3: Place the External 5V Terminal Block and Slide Switch](#step-3-place-the-external-5v-terminal-block-and-slide-switch)
    7. [Step 4: Place the Shrouded Headers](#step-4-place-the-shrouded-headers)
    8. [Step 5: Place the Pin Headers](#step-5-place-the-pin-headers)
    9. [Step 6: Place the Male Headers](#step-6-place-the-male-headers)
        1. [Step 6a: Place the Configuration Headers](#step-6a-place-the-configuration-headers)
        2. [Step 6b: Place the Breakout Connection Headers](#step-6b-place-the-breakout-connection-headers)
    10. [Step 7: Place the Female Headers](#step-7-place-the-female-headers)
        1. [Step 7a: Place the Teensy Sockets](#step-7a-place-the-teensy-sockets)
        2. [Step 7b: Place the GPS Module Socket](#step-7b-place-the-gps-module-socket)
        3. [Step 7c: Place the OLED Display Socket](#step-7c-place-the-oled-display-socket)
        4. [Step 7d: Place the Wi-Fi Module Sockets (Wee)](#step-7d-place-the-wi-fi-module-sockets-wee)
    11. [Step 8: Place the Daughter Boards](#step-8-place-the-daughter-boards)
        1. [Step 8a: Place the OpenLog Memory Unit](#step-8a-place-the-openlog-memory-unit)
        2. [Step 8b: Place the Pololu Switching Regulator](#step-8b-place-the-pololu-switching-regulator)
        3. [Step 8c: Place the Temperature and Humidity Sensor](#step-8c-place-the-temperature-and-humidity-sensor)
        4. [Step 8d: Place the GPS Module](#step-8d-place-the-gps-module)
        5. [Step 8e: Place the Wi-Fi Module (Wee)](#step-8e-place-the-wi-fi-module-wee)
        6. [Step 8f: Place the Teensyduino Module (uP)](#step-8f-place-the-teensyduino-module-up)
        7. [Step 8g: Place the OLED Display Module](#step-8g-place-the-oled-display-module)
    12. [Step 9: Complete the Assembly of the Main Board](#step-9-complete-the-assembly-of-the-main-board)
    13. [Wall Plug Adaptor Modification (optional)](#wall-plug-adaptor-modification-optional)
4. [Part 2: Mounting Components and Drilling Instructions](#part-2-mounting-components-and-drilling-instructions)  
    1. [Step 1. Drill Holes for Air Exhaust](#step-1-drill-holes-for-air-exhaust)
    2. [Step 2. Drill Holes for Air Intake](#step-2-drill-holes-for-air-intake)
    3. [Step 3. Drill the Hole for the USB Cable](#step-3-drill-the-hole-for-the-usb-cable)
    4. [Step 4. Mount the Air Exhaust Plate](#step-4-mount-the-air-exhaust-plate)
    5. [Step 5. Mount the Air Sensor](#step-5-mount-the-air-sensor)
    6. [Step 6. Before Mounting the PCB](#step-6-before-mounting-the-pcb)
    7. [Step 7. Mount the PCB](#step-7-mount-the-pcb)  
    8. [Step 8. Plug in the USB and Seal the Hole](#step-8-plug-in-the-usb-and-seal-the-hole) 
    9. [Step 9. Plug in the Cables](#step-9-plug-in-the-cables)
    10. [Step 10. Set Up the Air Kit Outside](#step-10-set-up-the-air-kit-outside)
    11. [Battery Power](#battery-power)
5. [Next Steps](#next-steps)  

# Introduction

This manual provides instructions for assembling the [Safecast Air Quality Monitoring Station kit](https://shop.kithub.cc/products/safecast-air-quality-monitoring-kit-beta-version) for the "Particulate Only" application.

We're happy to be able to deliver this high-performance air quality monitor with GPS logging and memory, which is currently being field-tested by Safecast volunteers.

These instructions cover both versions of the kit. 

The **Assembly Required version** involves three phases: [setting up the build environment](https://github.com/Safecast/Safecast-Air/wiki/How-To-Update-the-Firmware), electronics assembly, and mounting the hardware. This kit requires approximately two to four hours to complete.

The **Some Assembly Required version** comes with a pre-soldered printed circuit board (PCB) that powers on. Assembly involves setting up the build environment and mounting the electronics in the SE120 Serpac protective case. The estimated build time for this version of the kit is one hour.

You can purchase a kit at [KitHub.cc](https://shop.kithub.cc/collections/environmental-monitoring-kits/products/safecast-air-quality-monitoring-kit-beta-version).

If you have the Some Assembly Required, pre-soldered kit, you can skip the Electronics Assembly section of the instructions.

# Tools You'll Need

* Soldering iron or gun (for soldering, if applicable)
* Solder 60/40 (for soldering, if applicable)
* Tweezers (for soldering, if applicable)
* Screwdriver (small Phillips-head/plus)
* Needle-nose pliers
* Nippers (for cutting component leads)


# Part 1: Electronics Assembly

The first phase of putting the kit together involves assembling the electronic components. 

## General Recommendations

### Before You Start

- The temperature of the soldering iron should be about 300÷360 degrees Celsius (570÷680 degrees Fahrenheit). The optimal temperature depends on the iron tip size and the joint characteristics.

- Because smoke from solder is dangerous to your health, we recommend that you work in a well-ventilated area.
- Wear safety glasses when cutting off leads. 
- Be gentle with the kit, as some of the components are fragile.

### Common Soldering Problems

- You can find basic resources on soldering on the Internet. 

    - [Hand Soldering Training Course](http://www.almit.com/dloads/Agents/Hand%20Solder%20Training.pdf)
    - [Common Soldering Problems](https://learn.adafruit.com/adafruit-guide-excellent-soldering/common-problems)

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/solder-joint-examples.png]]

_Caption: Solder joint examples (credit: Adafruit)._

**NOTE:**

- The faster you bring up the joint temperature and the less time the soldering iron is on the joint, the less heat is transferred to the component. This is why, in general, a higher tip temperature results in faster soldering and a lower probability of damaging the components.

- Keep the iron tip clean. To clean it, wipe it on a wet sponge.

### Solder Flux Residue Cleaning

The solder flux residue can generally be removed by applying isopropyl alcohol with a trimmed-down paintbrush (the trimming increases firmness and makes the brush more effective for scrubbing), or an old toothbrush. 

The isopropyl alcohol leaves a thin residue when dry. To avoid this purely cosmetic issue, rinse the PCB with deionized (DI) water before the alcohol is evaporated. Then dry it completely with compressed air.

Flux removers are also available. Some of these are residue-free.

Use latex gloves, wear protective goggles, and work in a ventilated area.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pcb-cleaning-kits.png]]

_Caption: Printed circuit board (PCB) cleaning kits._

**NOTE:**

Soldering residues are a potential risk, especially in humid environments. The residues may cause corrosion and leakage currents. In turn, the leakage currents cause electrochemical migration of metal ions that, over the long term, may create low-resistance paths between adjacent pins on the PCB.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/cleaned-pcb.png]]

_Caption: Cleaned PCB solder joints._

As an alternative to the electronics assembly instructions on this page, you may choose to follow Safecast's own Electronics Assembly Instructions. If you follow Safecast's instructions, note that you should begin with the [Joystick Input](http://safecast.github.io/Safecast-Air/particulate_only/v4_pcb_2.html) section, as the steps before that have already been completed for your kit. 

[Safecast Electronics Assembly Instructions](http://safecast.github.io/Safecast-Air/particulate_only/)

## Change Notes

**Safecast V0.1R4**

1. Removed the dedicated header for the Amphenol/Shinyei particle sensor. Note that you can still connect this type of sensor to the UEXT header if desired.
2. Disconnected pin D33. This pin can be problematic if the state can’t be guaranteed at Teensy start up. The pin was used for the SPI CS line on the UEXT and WiFly/Xbee/Lora headers. The new version is now using pin D32 for the CS line.
3. Added an on-board temperature and humidity sensor (I2C). This addition will enable continuous temperature and humidity measurements, regardless of sensor configuration (single sensor, multi-sensor, etc.). In previous versions of the kit, the only temperature sensors were located on the gas sensor adaptor boards. As a result, the device only collected temperature measurements when the gas sensors were connected.
4. Added a MOSFET switch for controlling power to the WiFly/Xbee using the IO pin on the Teensy. This will allow the Teensy to toggle the power to the WiFly if it detects a problem (e.g., it is unresponsive).
5. Replaced some of the resistors, capacitors, and other through-hole components with surface mount components to make layout easier. We used the larger of the surface mount packages (SM0805).
6. Added the Safecast logo to the silkscreen (back).

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pbc-layout.png]]

_Caption: Layout of printed circuit board in Version 01.R4._

## Step 1: Sort and Check Parts

The parts come in several smaller bags that are inside the Serpac case. Identify, count, and check the parts against the parts list included in the delivery. 

A list of parts is also available on [this wiki](https://github.com/Safecast/Safecast-Air/wiki/Parts-List).

If parts are missing or damaged, contact us at [info@safecast.org](mailto:info@safecast.org).

**NOTE:** Be sure to mount the Particulate Sensor OPC-N2 and the Wee replacement Wi-Fi module that are shipped separately, rather than the ones delivered with the kit. The kit versions are no longer compatible, due to recent firmware changes.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/shipped-sep.png]]

_Caption: Sensor OPC-N2 (left) and replacement Wi-Fi module (right)._

## Main Printed Circuit Board Layout

The image below shows the top side of the main board, with the positions of the various components labeled.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/main-board-first-set-components.png]]

_Caption: Main board with pre-soldered SMT components._

## Step 2: Place the Resistor Array and Joystick

The device enables access to configuration menus through a five-position joystick toggle switch (S1). The switch is not yet enabled in firmware. A resistor array (U7) is also required. 

1. Solder the toggle switch and resistor array onto the board, as shown in the image below. Note that you can orient the array in any direction.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/resistorarray-toggleswitch-soldering.png]]

_Caption: Resistor array and toggle switch soldering._

## Step 3: Place the External 5V Terminal Block and Slide Switch

As an alternative to powering the device from the USB connector on the Teensy (500 mA limit), you may opt to use a higher current source. The slide switch (S2) can be used as an on/off switch for the device when using external 5V power. 

1. Solder the blue two-position terminal block and the slide switch onto the board as shown below. Make sure to position the terminal block with the connector side facing out. Position the switch side with the lever facing out.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/5v.png]]

_Caption: Placement of 5V terminal block and slide switch._

## Step 4: Place the Shrouded Headers

The main board can accept up to four shrouded headers for connecting sensors to the board. **NOTE:** In the "Particulate Only" board described here, the Alphasense gas sensor shrouded headers P1 and P2 are not provided. You will only need to install: 

- P9 (a single row of six pins) - Connects the Alphasense OPC-N2 particulate sensor
- P3 (two rows of five pins) - UEXT general purpose expansion header with I2C, SPI and UART interfaces; can also be used to connect additional analog inputs, such as a methane sensor

1. Solder these headers onto the board as shown in the images below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/placement-shrouded-headers.png]]

_Caption: Placement of the shrouded headers._

Afterwards, the main board should look like this:

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/main-board-first-set-components.png]]

_Caption: Main board with the first set of components._

## Step 5: Place the Pin Headers

The straight pin headers are long black components with pins or legs that are used to attach the breakouts (daughter boards) to the main board. There are multiple types and lengths of straight pins. You'll need to cut several of them to the proper size with wire cutters. 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pin-headers.png]]

_Caption: Male and female straight headers examples._

The kit contains all of the headers you'll need to attach all of the breakouts. The nine-pin male header for the GPS module comes in the GPS module bag, and the 8-pin length male header for the OLED comes in the OLED bag.

1. Cut the long headers to length. 

    **NOTE: Be careful when cutting the long headers to length**. While it's easiest to do this with wire cutters, it's also possible to score the headers with a knife and then snap them off. 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/cutting-straight-headers.png]]

_Caption: Cutting the straight headers to length._

2. If you need to cut a female header (socket) to length, we recommend scoring it first with a sharp knife. One pin gets lost in this operation.

**NOTE:** 

- The male headers have long pins on one side and short pins on the other. While they can be placed either way, we recommend orienting them so that the short pins attach to the main board and the long pins project above. This orientation will allow you to solder the long pins to the breakouts.   


- To visualize how the parts fit, study the parts, relevant photos, and diagrams. Afterwards, do a few dry test fits. The breakout boards can usually be used as placement aids for the headers.   


- We recommend soldering the pins at each end first, and then checking to make sure the header is perpendicular and properly aligned before soldering the remaining pins.  


- It's typically easier to solder the headers to the main board first, and then to each of the breakouts. However, it's also possible to attach them to the breakouts first, and then to the main board.   

 
- While the order of installation isn't critical, it's best to follow the recommended sequence, due to the heights and placement of the breakouts.  

The image below shows where to place all of the male and female pin headers.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pin-headers-placement-guide.png]]

_Caption: Pin headers placement guide._

## Step 6: Place the Male Headers

### Step 6a: Place the Configuration Headers

These pins provide access to additional features on the Teensy microcontroller board, as well as some additional configuration options for the device.

- AOUT (P8) - Provides access to the onboard DAC (digital to analog converter) on the Teensy.
- 3V3SEL (P4) - Selects between the 3.3V regulator on the Teensy or the higher-current external 3.3V Pololu regulator. 
- PROG (P7) - Provides access to the Teensy program signal which reboots the microcontroller into Bootloader mode (development option).
- VBUS (P5) - Connects the external power to the Teensy. If using the external power, put a jumper on these pins.
- UEXT VOUT (P11) - Selects the power for the UEXT expansion header (5V or 3.3V); to select 5V, for example, place a jumper on the right pins

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/config-presetting-headers-pcb-pos.png]]

_Caption: Configuration presetting headers PCB positions._

The kit includes a 36-position male breakaway header and two of the 2x2 pin headers. 

1. Carefully snap off three sets of two-position pin headers (2x1) from the breakaway header. 
2. Keeping the longer pins facing up, solder the 2x2 pins into positions P4 and P11.
3. Solder the 2x1 headers into positions P5, P7, and P8 (with the longer pins facing up).

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Placement-guide-for-Configuration-Headers.png]]

_Caption: Placement guide for configuration headers._

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/configuration-headers-in-place.png]]

_Caption: Configuration headers in place._

### Step 6b: Place the Breakout Connection Headers

1. Break a four-pin, six-pin, two-pin, and seven-pin header off of the same breakaway male header from the previous step.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/prepared-breakout-headers.png]]

_Caption: Prepared breakout headers._

2. Solder the six-pin and four-pin into positions U4 and U5, as shown in the image below. Solder with the shorter pin side facing up. You'll use these headers to connect the OpenLog SD card data logger and the Pololu 3V3 optional power regulator later on.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/openlog-headers.png]]

_Caption: OpenLog and 3.3V regulator headers._

3. Solder the seven-pin header into position U9, as shown in the image below. Solder with the shorter pin side facing up. You'll use this header to connect the Adafruit temperature and humidity sensor later on.

4. Solder the two-pin header into position P10. Solder with the longer pin side facing up. This header can be used with a jumper to change the I2C address of the Adafruit temperature and humidity sensor in the event of a conflict with an optional device on the UEXT header.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/adafruit-temp-humidity.png]]

_Caption: Adafruit temperature and humidity sensor and I2C jumper headers._

## Step 7: Place the Female Headers

### Step 7a: Place the Teensy Sockets

Use the pairs of five, seven, and 13-position female headers in the kit to build up a Teensy interconnecting header on the main board.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/teensy-conn-female-headers.png]]

_Caption: Teensy connection female headers._

1. Start with one of the two five-position headers. Use wire clippers to cut off the second pin leg.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/remov-1pin-leg-5pos-female-header.png]]

_Caption: Removing one pin leg from five-position female header._

2. Place the cut header onto the board and solder it.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/mod-5pos-fem-header-soldered.png]]

_Caption: Modified five-position female header soldered in place._

3. Continue to build up the rest of the headers, using the images below as a guide.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/teensy-sockets-mounting-steps.png]]

_Caption: Steps for mounting the Teensy sockets._

You'll use these female headers to connect the Teensy later on.

### Step 7b: Place the GPS Module Socket

1. Solder a nine-position female header into position U1.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/gps-mounting.png]]

_Caption: Steps for mounting the GPS nine-pin socket._

### Step 7c: Place the OLED Display Socket

1. Solder an eight-position female header into position U3.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/oled-mounting.png]]

_Caption: Steps for mounting the OLED display eight-pin socket._

### Step 7d: Place the Wi-Fi Module Sockets (Wee)

Solder the two 10-position XBEE/Wee headers into the board at position U2. These are shorter than the ones you used in the previous steps. 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/wee-mounting.png]]

_Caption: Steps for mounting the Wi-Fi module (Wee) 10-pin sockets._

## Step 8: Place the Daughter Boards

Daughter boards are also referred to as breakouts or “shields.” The kit contains the following daughter boards:

- OpenLog memory unit
- 3.3V switching regulator
- Temperature and humidity sensor
- GPS module
 -Wi-Fi module
- Teensyduino microprocessor module
- OLED display

Each module comes in its own small bag or package. 

They must be soldered to the main board, with the exception of the Teensyduino, the GPSand the OLED Display. These last ones must be provided with pin headers, and then plugged into their female headers (see previous sections).

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Placement-Guide-for-Breakout-Modules.png]]

_Caption: Placement guide for breakout modules._

### Step 8a: Place the OpenLog Memory Unit

The OpenLog memory unit writes the data to a micro-SD card.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/openlog-unit.png]]

_Caption: OpenLog unit with Micro-SD card._

1. Place a six-pin length of male header into the six holes at the top of the "OPEN LOG" spot on the main board. The long pins should be facing up.
2. Solder the six pins of the header to the OpenLog from above. 
    NOTE: The other four holes of the OpenLog module remain unused. 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/openlog-unit-soldered.png]]

_Caption: OpenLog unit soldered on main board._ 

3. Insert the Micro-SD card into the Micro-SD slot with the card's gold terminals facing up. Gently push the card in until it clicks into place.

### Step 8b: Place the Pololu Switching Regulator

You may want to use the higher current Pololu regulator when using the Xbee or WiFly modules. This unit writes the data to a micro-SD card.

1. Place the Pololu 3.3V module onto the four-pin header with the components side facing down, then solder it into place, as shown in the image below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/switching-regulator-soldered.png]]

_Caption: 3.3V Switching regulator soldered in place._

### Step 8c: Place the Temperature and Humidity Sensor

1. Place the temperature and humidity sensor onto the seven-pin header, then solder it into place, as shown in the image below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/temp-humid-sensor-soldered.png]]

_Caption: Temperature and humidity sensor soldered in place._

### Step 8d: Place the GPS Module

The Global Positioning System (GPS) receiver records latitude and longitude coordinates for the locations where the readings are taken.

**NOTE:** The unit comes with a male pin header strip and a metal battery clip.

_Caption: GPS Complete Kit._ 

1. Cut the male header to a nine-position length, and solder it to the GPS module.

**Assemble the Pin Headers** 

2. Mount two female-female standoffs to the main board, fixing them with two screws from the back side. The standoffs will help keep the header properly positioned while soldering it.
3. Place the GPS board on its nine-pin male header, and fasten the board to the standoffs with screws.
4. Solder the nine-pin male header to the top of the GPS breakout.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/gps-board-with-headers-back.png]]

_Caption: GPS board with headers (back side)._

**Battery Clip**

**NOTE:** The battery clip is strictly optional; simply set it aside and skip this step to simplify installation.  

5. Wet the battery clip contacts and their PCB pads with a thin layer of solder.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/preparing-the-battery-clip-mount.png]]

_Caption: Preparing the battery clip mount._

6. Secure the GPS board in a vise (or with a “third hand”), with the components facing down.
7. Using tweezers, keep the battery clip in place AND well-centered on the two pads of the PCB. 
8. Solder the battery clip.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/battery-clip-soldering.png]]

_Caption: Battery clip soldering._

**Trimming the GPS Standoffs**

**NOTE:** The battery clip is strictly optional. If you're not installing the clip, skip this step.

With the battery clip in place, the two metal standoffs may touch the battery clip and get at the positive voltage of the battery. If necessary, this contact can be avoided by trimming the edges of the standoffs, as shown in the following images.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Trimming-the-GPS-Standoffs.png]]

_Caption: Trimming the GPS standoffs._

**Mount the GPS Module**

9. Place the GPS module on the main board by inserting it into the nine-pin female header.

10. Secure the GPS module with two screws, as shown below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/gps-module-mounted.png]]

_Caption: GPS module mounted on main board._

### Step 8e: Place the Wi-Fi Module (Wee)

1. Insert the Wi-Fi RF module into the sockets, as shown in the image below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/wifi-module-in-place.png]]

_Caption: Wi-Fi module in place._

### Step 8f: Place the Teensyduino Module (uP)

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/teensyduino-board.png]]

_Caption: Teensyduino board._

2. Complete the Teensy board with the following male headers: 

- One surface-mount (SMT) 2x7 pin
- Two 14 pins 
- One five pin
- One modified five pin (with one pin removed) 

**11.6.1 SMT (2x7-position) header mount**

The SMT header has two rows of seven pins with flat foot terminals.

3. Place the board solder side up with the board flat. 
4. Wet one end terminal of the header and the corresponding pad on the Teensy board with a thin layer of solder.
5. Locate the Teensy header over the solder pads, carefully centering the feet over the pads. 
6. Solder the pre-tinned end terminal to secure the header.
7. Check the alignment, then reposition if required by reheating the end terminal. 
8. Once the alignment is correct, solder the remaining terminals.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pre-tinning-smt.png]]

_Caption: Pre-tinning for SMT header first end soldering._

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/SMT-header-soldered.png]]

_Caption: SMT header soldered._

**Mount the 14-Position and Five-Position Headers** 

9. Install two 14-pin headers on the sides.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/14pos-headers-in-place.png]]

_Caption: 14-position headers in place._

**NOTE:** The plastic body of the five-position header that must be placed at the end of the Teensy module could interfere with the end of the adjacent SMT header slightly (see the image above for a visualization). 

10. Determine whether there is interference. 
11. Should the problem occur, trim one side of the five-pin terminal case (the one facing the SMT header), rubbing it on sandpaper.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/misaligned-end-header.png]]

_Caption: Example of misaligned end header._

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/thinning-the-5pos-end-header.png]]

_Caption: Thinning the five-position end header._

12. If necessary, use a sharp cutting tool to also remove a bit of plastic from the end of the SMT header.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/thinning-the-5pos-end-header.png]]

_Caption: Trimming the SMT header case._

13. Verify that the five-position header is correctly aligned with the end pins of the two five-position headers, then solder it in place.
14. If necessary, reposition the header by reheating the soldered terminal.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/mod-5pos-fem-header-soldered.png]]

**Modified Five-Position Header Mount**

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/place-for-modified-5pin-header.png]]

_Caption: Place for modified five-pin header._

15. Remove the second pin from the last five-position terminal by simply pulling it out of the assembly. 
Solder the modified header to the Teensy board.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/pin-removal.png]]

_Caption: Pin removal._

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/completed-teensy-board.png]]

_Caption: Completed Teensy board._

### Step 8g: Place the OLED Display Module

1. Mount two metal standoffs (female-female) on the main board, close to the female header of the display module (with the screws on the back side).
2. Insert the long pins of the eight-position male header that comes with the OLED display into the main board eight-pin socket. 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/oled-display-8pos-male.png]]

_Caption: OLED display delivered with eight-position male header._

3. Fasten the OLED module to the metal standoffs with two screws. Proceed carefully to avoid damaging the OLED screen.
4. Solder the display header pins.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Installed-OLED-Display.png]]

_Caption: Installed OLED display._

## Step 9: Complete the Assembly of the Main Board

The main board should now look like this: 

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/finished-board.png]]

_Caption: Finished board._

1. Attach four standoffs to the back side of the main board, through the holes in the corners. Fasten them with screws.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/main-board-with-standoffs.png]]

_Caption: Main board with standoffs._

2. Finally, attach the acrylic supporting plate to the main board, as shown in the image below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/main-board-mounted-on-acrylic-plate.png]]

_Caption: Main board mounted on acrylic plate._

Congratulations! You've completed the first phase of the assembly procedures.

## Wall Plug Adaptor Modification (optional)

This section describes how a U.S. standard SFE-5V2AU wall adaptor power supply with a NEMA 1-15 plug (that has two parallel blades) can be fitted with a European standard (CEE 7/16) Europlug.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/wall-adaptor-and-europlug.png]]

_Caption: SFE-5V2AU Wall Adapter (US Standard) and Europlug._

To convert the plug for use in Europe, you will need the following items: 

- An AC cable that terminates with a Europlug (standard 2-pin), with live and neutral wires only. Such cables are available [on Amazon](https://www.amazon.com/SF-Cable-6ft-EN50075-European/dp/B01AQ6FCY6/ref=sr_1_21?s=aht&ie=UTF8&qid=1489928096&sr=1-21&keywords=2-pin+Standard+Power+Cord).

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/ac-power-cord-with-2-pin-Europlug.png]]

_Caption: AC power cord with 2-pin Europlug._

- A cable protection rubber grommet (possibly with a flexible extension sleeve) for 6 mm cables.
These are available from [RS Components Ltd](http://uk.rs-online.com/web/p/cable-grommets-grommet-strips/0543282/?searchTerm=543-282&relevancy-data=636F3D3126696E3D4931384E525353746F636B4E756D6265724D504E266C753D656E266D6D3D6D61746368616C6C26706D3D5E283F69292852537C5253207C52532D293F5C647B337D285C73293F5B5C732D2F255C2E2C5D285C73293F5C647B332C347D2426706F3D313426736E3D592673743D52535F53544F434B5F4E554D4245522677633D4E4F4E45267573743D3534332D323832267374613D3035343332383226) and other sources.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/rubber-grommets-with-sleeve.png]]

_Caption: Rubber grommets with sleeve._

1. Open the wall adapter (rear cover) by releasing its securing screw.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Opened-SFE-5V2AU-Wall-Adapter.png]]

_Caption: Opened SFE-5V2AU wall adapter._

2. Unsolder the black AC wires from the PCB and from the two blades in the plastic back plate. Clean the PCB holes.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/ac-wires-removed-from-PCB.png]]

_Caption: AC wires removed from PCB._

3. Place the back plate with blades in a vise. Heat the blades carefully with the iron tip to soften the plastic. Extract the blades from the molded case, pulling them from the soldering side:

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/blades-removal-steps.png]]

_Caption: Blade removal steps._

4. Drill a hole that has a sufficient diameter (9.5 mm) in the upper blade slot, and place the grommet by forcing it into the hole.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/mounting-the-cable-protection-grommet.png]]

_Caption: Mounting the cable protection grommet._ 

5. Cut away the female receptacle from the AC power cord.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/cutting-away-the-socket.png]]

_Caption: Cutting away the socket._

6. Insert the free end of the AC cable into the grommet.
7. Remove the outer sheath of the two-core main cable for a length of about 6 cm.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Preparing-the-AC-cord.png]]

_Caption: Preparing the AC cord._

8. Take care not to damage the insulation of the inner wires. With a sharp blade, make an initial shallow cut around the jacket. Bend the cable at the cut and make small, gentle cuts until the jacket pulls away and exposes the inner wires.
9. Strip the ends of the two inner wires (blue and brown) bare for about 4÷5 mm, and twist them so as to avoid loose strand ends that may cause short-circuits.
10. Insert the twisted strands into the PCB holes and solder them.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/Soldering-the-AC-wires-to-the-PCB.png]]

_Caption: Soldering the AC wires to the PCB._

11. Wrap a cable tie around the AC cable and tighten it as shown in the image below.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/ac%20wires-secured-with-a-cable-tie.png]]

_Caption: AC wires secured with a cable tie._

12. Insert the PCB into the body (backshell) of the wall adapter:

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/wall-adapter-with-PCB-back-in-place.png]]

_Caption: Wall adapter with PCB back in place._

13. Close the wall adapter and secure it by tightening the fixing screw.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/electronics-assembly/finished-wall-adapter-with-Europlug.png]]

_Caption: Finished wall adapter with Europlug._


## Part 2: Mounting Components and Drilling Instructions

After assembling the electronic components, you will need to mount the Safecast Air parts into the Serpac case. These instructions guide you through the process. This is the first version of the instructions, so not everything is exact. As Beta testers, we look to you to offer ideas on how to improve the design and make this kit easier to build. Please provide all thoughts and feedback in the [Safecast Air forum](https://groups.google.com/forum/#!forum/safecast-air).
  

TIME:    
~30-45 mins


### Step 1. Drill Holes for Air Exhaust

Note that when we refer to the left and right side of the Serpac case, the case clasp is facing you. Place the exhaust plate on the right side of the case, in the middle, and trace the circles with your pen or marker. You can use Scotch tape to temporarily hold the plate in place.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/1.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/2.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/3.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/4.png]]

### Step 2. Drill Holes for Air Intake

Note that this is the least precise step of this process. 


1. Use your marker to color the intake valve.
2. Look at the left side of the case. Place the air sensor in the back left of the box with the intake port facing left.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/5.png]]

The intake tube should have left a mark on the inside of the case.


Using your pen or marker, place a mark on the inside of the case where the middle of the port is. 


Use a pin or small, sharp tool to poke a hole through the middle of the intake tube.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/6.png]]

If you don’t have a small, sharp tool that will poke through the case, looking at the left outside of the case, hold the case up to the light and place a mark that matches the mark you made on the inside of the case. It’s approximately 14 mm under the lip of the case. THIS IS APPROXIMATE.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/7.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/8.png]]

As you can see here, we made a couple of mistakes when drilling the hole for the air intake port. It’s most important to make sure that the air sensor port will fit through the hole, that the sensor will be secure in the case, and that the lid will close. We plugged the unused ‘oops’ holes with hot glue. Do not fill the air sensor intake port with glue!

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/9.png]]

### Step 3. Drill the Hole for the USB Cable

Because the drill bit that we suggest using for the other holes isn’t big enough for the head of the USB cable, we suggest drilling two holes side by side.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/10.png]]

Check that the USB head will fit through the hole.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/11.png]]

### Step 4. Mount the Air Exhaust Plate

Cut the aluminum mesh so that it’s the same size as the acrylic exhaust plate. Please be careful, as it’s sharp metal.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/12.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/13.png]]

Place a couple dabs of glue or strong double-sided tape on the plate. Be sure to avoid the holes. Glue on the aluminum mesh.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/14.png]]

Line up the holes on the plate with the holes on the case (with the mesh between the case and the plate). Press firmly to hold in place. This prevents bugs from getting in.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/15.png]]

### Step 5. Mount the Air Sensor

Place a strip of double-sided foam tape on the left side of the air sensor next to the intake port.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/16.png]]

Place the air sensor in the case with the port poking through the hole. Firmly press the sensor against the inside wall of the case.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/17.png]]

### Step 6. Before Mounting the PCB

We included a couple of jumpers in your parts bag; they are black, square components. Here’s where to place them.

1. On the "UEXT VOUT" header selecting the 5V setting. This is needed for the pull-ups on the SHT31 temperature and humidity sensor, which are shared with I2C on the UEXT header.   
2. On the 3VSEL header selecting a 3.3V voltage source - TNY.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/18.png]]

### Step 7. Mount the PCB

Using the four standoffs and the eight screws, mount the bottom of the PCB to the acrylic plate. 

Stick a few pieces of the double-sided foam tape to the bottom of the acrylic plate, and then mount the plate to the inside right of the case lid.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/19.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/20.png]]

### Step 8. Plug in the USB and Seal the Hole

Feed the USB cable through the hole and plug it into the Teensy board. Determine how much cord length is required to open and close the case. Unplug the cable and knot it inside the case, where the hole is. This will prevent the cable from sliding out.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/21.png]]

Glue in the hole to create a seal.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/22.png]]

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/23.png]]

### Step 9. Plug in the Cables

Plug your air sensor cable into the air sensor and the OPC-N2 header on the PCB. Plug the power cord into a wall socket. Check that everything boots up as expected. You should start to see readings in about 60 seconds (see below if you want to use a battery instead of the power cord).

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/24.png]]

### Step 10. Set Up the Air Kit Outside

Find an appropriate location outside that has access to a power outlet, is easily accessible, and that won't attract thieves. Plug in the power. Check that it boots up and takes readings (PM 1.0, 2.5, 10, humidity, and temperature). Close up the case.

[[https://github.com/Safecast/Safecast-Air/blob/master/images/hardware-instructions/25.png]]

### Battery Power

You will notice that there's empty space in the bottom of the Serpac case. The space is deliberate; it allows flexibility as the Beta team determines the best placement of the components. It also allows you to add more components, such as a battery.

Note that using a battery will be extra work for you because you’ll need to charge it frequently.

Use a portable external battery pack for charging phones, etc.  They have their own recharging circuitry, and simply plug into the Teensy's USB port. Here are two recommendations:

[https://www.amazon.com/gp/product/B00V9SLR0O/ref=oh_aui_detailpage_o05_s01?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B00V9SLR0O/ref=oh_aui_detailpage_o05_s01?ie=UTF8&psc=1)

[https://www.amazon.com/gp/product/B00H8A2QY8/ref=oh_aui_detailpage_o05_s01?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B00H8A2QY8/ref=oh_aui_detailpage_o05_s01?ie=UTF8&psc=1)

The larger 10400mAh battery will run the sensor for at least 24 hours. 

Because these batteries are really chargers, they require a minimum current draw. If the current draw is below the minimum, they will automatically shutdown after a period of time. The OPC-N2 particulate sensor has a fairly high current draw, and is sufficient. However, the Teensy by itself (with no sensor attached) draws very little current, and is below the minimum level. This is only an issue when trying to power the Teensy without the OPC-N2 sensor. 

Note that the PCB also has a 5V input. It is possible to battery + voltage regulator to this. Be careful not to attach power to this and the Teensy's USB port at the same time, unless you've cut the special trace on the bottom on the Teensy. There are some notes here: [https://www.pjrc.com/teensy/external_power.html](https://www.pjrc.com/teensy/external_power.html). 

For the most part, the external battery/charging packs are the easiest to use.  I generally Velcro them into the enclosure so they can be hot-swapped. Buy two battery packs, and then leave one charging while you use the device. Then swap when they are running low. They have LED indicators for the battery level. 

## Next Steps

Now you’re ready to use your Safecast Air! For operating instructions, see the [Operations Manual](https://github.com/Safecast/Safecast-Air/wiki/Operations-Manual).