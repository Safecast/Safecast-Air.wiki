## Safecast Air Kit Assembly Instructions, PCB Version 01.R4, Document Version 1 (Updated April 2017)

# Table of Contents

1. [Introduction](#introduction)  
2. [Tools You'll Need](#tools-youll-need)  
3. [Parts List](#parts-list)  
4. [Electronics Assembly](#electronics-assembly) 
    1. [General Recommendations](#general-recommendations)
        1. [Before You Start](#before-you-start) 
        2. [Common Soldering Problems](#common-soldering-problems)
        3. [Solder Flux Residue Cleaning](#solder-flux-residue-cleaning)
    2. [Safecast V0.1R4 Change Notes](#safecast-v0.1r4-change-notes)
    3. [Sort and Check Parts](#sort-and-check-parts)
    4. [Main Printed Circuit Board Layout](#main-printed-circuit-board-layout)
    5. [Resistor Array and Joystick Placement](#resistor-array-and-joystick-placement)
5. [Mounting Components and Drilling Instructions](#mounting-components-and-drilling-instructions)  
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
    11. [Battery Powered](#battery-powered)
6. [Next Steps](#next-steps)  

# Introduction

This manual provides instructions for assembling the [Safecast Air Quality Monitoring Station kit](https://shop.kithub.cc/products/safecast-air-quality-monitoring-kit-beta-version) for the "Particulate Only" application.

We're happy to be able to deliver this high-performance air quality monitor with GPS logging and memory, which is currently being field-tested by Safecast volunteers.

These instructions cover both versions of the kit. 

The **Assembly Required version** involves three phases: setting up the build environment, electronics assembly, and mounting the hardware. This kit requires approximately two to four hours to complete.

The **Some Assembly Required version** comes with a pre-soldered printed circuit board (PCB) that powers on. Assembly involves setting up the build environment and mounting the electronics in the SE120 Serpac protective case. The estimated build time for this version of the kit is one hour.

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

See the Parts List [here](https://github.com/Safecast/Safecast-Air/wiki/Parts-List). 

## Electronics Assembly

The first step is to assemble the electronic components. 

### General Recommendations

#### Before You Start

- Solder iron temperature should be about 300÷360 degrees Celsius (570÷680 degrees Fahrenheit). The optimal temperature depends on the iron tip size and on the joint characteristics.

- Because smoke from solder is dangerous for your health, you should work in a well-ventilated area.

- Wear safety glasses when cutting off leads. They become needle-like projectiles that could blind you or your cat.

- Be gentle with the kit, as some of the components are fragile.

#### Common Soldering Problems

- You can find [basic resources on soldering](http://www.almit.com/dloads/Agents/Hand%20Solder%20Training.pdf) and [how to identify and avoid the most common soldering problems](https://learn.adafruit.com/adafruit-guide-excellent-soldering/common-problems) on the Internet. 


Caption: Solder Joint Examples (from Adafruit)

**NOTE:**

- The quicker the joint temperature is brought up and the less time the soldering iron is on the joint and less heat is transferred to the component. This is why, in general, a higher tip temperature results in faster soldering and a lower probability of damaging the components being soldered.

- Keep clean the iron tip (wipe it on a wet sponge).

#### Solder Flux Residue Cleaning

Generally, the solder flux residue can be removed using, for instance, isopropyl alcohol with a trimmed down paint brush (more firm for scrubbing), or an old toothbrush. More specific flux removers (possibly with zero reside) are also available.

- Use latex gloves and protective goggles, and work in a ventilated area.

- The isopropyl alcohol leaves a thin residue when dry. To avoid this purely cosmetic issue, rinse the PCB with deionized (DI) water before the alcohol is evaporated. Then dry it completely with compressed air.

Caption: Printed circuit board (PCB) cleaning kits.

**NOTE:**

Soldering residues are a potential risk, especially in humid environments. They may cause corrosion and leakage currents. In turn, the leakage currents cause electrochemical migration of metal ions that in the long term may create low-resistance paths between adjacent pins of the PCB.

Caption: Cleaned PCB solder joints

You can also choose to follow the Safecast Electronics Assembly Instructions. _Note that you should begin with the [Joystick Input](http://safecast.github.io/Safecast-Air/particulate_only/v4_pcb_2.html) section, as we’ve already completed the previous steps for you_.

[Safecast Electronics Assembly Instructions](http://safecast.github.io/Safecast-Air/particulate_only/)

### Safecast V0.1R4 Change Notes

1. Removed header for Amphenol/Shinyei particle sensor. Note that this type of sensor could still be connected to the UEXT header if someone wants to use this type of sensor - we just removed the dedicated header for this.
2. Disconnected pin D33. This pin can be problematic if state can’t be guaranteed at Teensy start up. This pin was used for SPI CS line on UEXT and wifly/XBEE/Lora header. New version is now using pin D32 for the CS line.
3. Added on-board temperature and humidity sensor (I2C). This way the device will always have temperature and humidity regardless of sensor configuration (single sensor, multi-sensor, etc). In previous versions the only temperature sensors were on the gas sensor adaptor boards - so the device only had temperature measurements when the gas sensors were connected.
4. Added mosfet switch for controlling power to wifly/XBEE using IO pin on the Teensy. This way the Teensy can toggle the power to the Wifly if it detects that there is an issue e.g. it is unresponsive.
5. Replaced some of the existing through-hole components - resistors,
capacitors - with surface mount components. This makes layout easier. Used the larger of the surface mount packages e.g. SM0805.
6. Added the Safecast logo to the silkscreen (back).





Figure 6: Layout of Printed Circuit Board in Version 01.R4

### Sort and Check Parts

The parts are packed in several smaller bags placed into the Serpac case. Identify, count and check the parts against the parts list included in the delivery. 

**NOTE:** The Particulate SensorOPC-N2and the Wee replacement WiFi module (to be mounted instead of the one delivered with the kit, not suitable because of recent firmware changes) are shipped separately.

A list of parts is also available on [this wiki](https://github.com/Safecast/Safecast-Air/wiki/Parts-List).

If parts are missing or damaged, contact us at [info@safecast.org](mailto:info@safecast.org).

Caption: Sensor OPC-N2(left) and replacement WiFi module (right)

### Main Printed Circuit Board Layout

The top side of the main board is shown in the following photo, where the positions of the different components have been identified:



Caption: Main Board with pre-soldered SMT components

### Resistor Array and Joystick Placement

A 5-position joystick toggle switch (S1) is used for accessing device configuration menus. It is not yet enabled in firmware. A resistor array (U7) is also required.Solder the toggle switch and resistor array onto the board as shown here below (the array orientation is not important):


Caption: Resistor array and toggle switch soldering


## Mounting Components and Drilling Instructions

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

### Battery Powered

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