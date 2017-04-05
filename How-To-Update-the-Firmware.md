# Table of Contents

1. [Installing the Firmware](#installing-the-firmware)  
    1. [External Packages](#external-packages)
    2. [Safecast Firmware Files](#safecast-firmware-files)
    3. [Configuration](#configuration)
2. [Editing the Safecast Text File](#editing-the-safecast-text-file)  
3. [Setting Up the Wifi Connection](#setting-up-the-wifi-connection)  
    1. [About the Safecast API](#about-the-safecast-api)


# Installing the Firmware

Firmware is software that’s embedded in a device or piece of hardware. To manage your firmware, you will need to install two packages from the Internet, as well as the Safecast firmware files.

## External Packages

The first package you'll need is Arduino IDE, an open source electronics software program you'll use to update the Teensy Arduino board. You can find instructions, tutorials, and other helpful information at the [Arduino website](https://www.arduino.cc/en/Guide/HomePage).


The second is Teensy, a software add-on for Arduino that allows you to build and run sketches on the Teensy circuit board. The Teensy board comes with the firmware already installed. You’ll use the Teensy software to update the existing firmware later on, but install it now. You may also need to update the Teensy firmware again if Safecast makes its own firmware updates.


1. Install [Arduino IDE 1.6.11](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous).
2. Install [Teensy 3.2](https://www.pjrc.com/teensy/teensyduino.html). _Caution: if you navigate to the Download+Install link and select the software, you will get the latest version, which is 1.34. This is not the version you need. Be sure to download either version 1.32 or 1.33._
3. After the download is complete, open the main project folder, **pjrc_2016_12_14**. Open the **teensy** subfolder, then the **td_133** folder. This folder contains an installation file for each supported operating system.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/teensy-folders.png]]
4. Double-click on the file that corresponds to your computer’s operating system to begin the installation. 
5. Follow the prompts and complete the installation process.
    [[https://github.com/Safecast/Safecast-Air/blob/master/images/teensy-install.png]]

## Safecast Firmware Files

Download the Safecast [firmware files](https://github.com/Safecast/Safecast-Air/tree/master/firmware) onto your computer. 
_Note: For the Beta period, use the files from the particulate_only folder._

While this link goes directly to the location of the firmware files, you’ll need to follow a few additional steps to actually download them.

1. Click on the **[Safecast-Air](https://github.com/Safecast/Safecast-Air) breadcrumb link**.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/github-breadcrumb-link.png]]

2. Click the green **Clone or download** button.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/clone.png]]
       
3. Select **Download ZIP**.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/zip.png]]

4. After the file downloads, move it a folder that makes sense, such as a “KitHub” folder.

5. Extract the ZIP file.

## Configuration

Configure Arduino so that it recognizes the Teensy board, and make sure that your Arduino sketchbook location is pointing to the location where you just added the Safecast Air firmware files on your local drive.

1. Connect the Teensy to your computer using a USB cable.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/usb.png]]
        
2. Launch the Arduino IDE application.
3. From the Arduino menu, select About Arduino.
4. You should see the following window with the Arduino 1.6.11 and Teensyduino 1.33 indicated at the top. This verifies that you are ready to configure the setup.

    [[https://github.com/Safecast/Safecast-Air/blob/master/images/about-arduino.png]]

5. Browse to the location of your Safecast-Air-Master firmware download and select the firmware subfolder.
6. Go to **File | Open**, then navigate to the firmware/particulate_only subdirectory. Select the particulate_only.ino file. 
7. Configure the settings for the Teensy board.
    * Go to **Tools | Board** and select the board type (Teensy 3.1/3.2). 
    * Go to **Tools | USB** Type and select the  USB type (Serial). 
    * Go to **Tools | CPU** Speed and select the CPU speed (72MHz). 
    * Go to **Tools | Port** and select the port associated with your Teensy 3.2 device, e.g. COM1 (Windows) or  /dev/ttyACM0 (Linux). 

    * Build the firmware by selecting the **Sketch | Verify/Compile** menu item (or the "check mark" menu icon).
    * Go to **File | Sketchbook | particulate_only**.

        [[https://github.com/Safecast/Safecast-Air/blob/master/images/sketch.png]]

    * After the sketch loads, select **Sketch | Upload** (or the "right arrow" menu icon) to upload the firmware to your Teensy 3.2. 

        [[https://github.com/Safecast/Safecast-Air/blob/master/images/upload-sketch.png]]

        The sketch should compile and create a hex file, then load it onto the Teensy board. You may have to push the silver button on the Teensy. You should note any errors that may occur during this process. Errors will appear at the bottom of the Arduino screen.

    * Restart the Arduino IDE.

# Editing the Safecast Text File

The SD card comes with two pre-loaded files, config.txt and safecast.txt. You do not need to make any changes to config.txt. In the next step, you will edit the safecast.txt file to configure your wifi connection. You will also need to enter your Safecast account information and API key.

# Setting Up the Wifi Connection

1. Insert the SD card into your computer.
2. Open the safecast.txt file in a text editor that uses ASCII encoding (UTF-8 encoding will cause errors). We recommend using [Textmate](http://macromates.com/) for Mac and [EditPad Lite](http://www.editpadlite.com/) for Windows. Both of these editors are free. 
3. Edit the safecast.txt to include your:
    * Safecast username
    * Wifi ID and password
    * Safecast API key
4. Save the file.


After completing these steps, your safecast.txt file should look like this:

[[https://github.com/Safecast/Safecast-Air/blob/master/images/safecast.txt.png]]

The second to last line, opcn2_ids, contains information about the particulate sensor. The last line contains IDs for the humidity and temperature sensors.

## About the Safecast API

Your device is designed to submit data to the Safecast database through the Safecast API. To enable data submission, you’ll need to obtain an API key. The key is a credential that gives you access to the API, much like a username and password give you access to an email account.

If you’re a Safecast Air beta tester, we’ll send you the API key privately. Once the kit is out of beta testing, users will [register on the Safecast site](https://api.safecast.org/en-US/users/sign_up) to get an API key. 

You can learn about how the Safecast API works by visiting the [API documentation](https://api.safecast.org/).





