# Installing the Firmware

Firmware is software that’s embedded in a device or piece of hardware. To manage your firmware, you will need to install two packages from the Internet, as well as the Safecast firmware files.


The first is Arduino IDE, an open source electronics software program. You can find instructions, tutorials, and other helpful information at the [Arduino website](https://www.arduino.cc/en/Guide/HomePage).


The second is Teensy, a software add-on for Arduino that allows you to build and run sketches on the Teensy circuit board. The Teensy board comes with the firmware already installed. You’ll use the Teensy software to update the existing firmware later on, but install it now.


To set up the firmware:


1. Install [Arduino IDE 1.6.11](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous).
2. Install [Teensy 3.2](https://www.pjrc.com/teensy/teensyduino.html). _Caution: if you navigate to the Download+Install link and select the software, you will get the latest version, which is 1.34. This is not the version you need. Be sure to download either version 1.32 or 1.33._
    * After the download is complete, open the main project folder, **pjrc_2016_12_14**. Open the **teensy** subfolder, then the **td_133** folder. This folder contains an installation file for each supported operating system.

    ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/teensy-folders.png)

    * Double-click on the file that corresponds to your computer’s operating system to begin installation. Follow the prompts and complete the installation process.

    ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/teensy-install.png)

    * Download the Safecast [firmware files](https://github.com/Safecast/Safecast-Air/tree/master/firmware) onto your computer. 
_Note: For the Beta period, use the files from the particulate_only folder._



While this link goes directly to the location of the firmware files, you’ll need to follow a few additional steps to actually download them.

        * Click on the **[Safecast-Air](https://github.com/Safecast/Safecast-Air) breadcrumb link**.

        ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/github-breadcrumb-link.png)

        * Click the green **Clone or download** button.

        https://dl.dropboxusercontent.com/u/46299238/KitHub/clone.png
       
        * Select **Download ZIP**.

        ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/zip.png)

        * After the file downloads, move it a folder that makes sense, such as a “KitHub” folder.

        * Extract the ZIP file.

    4. Configure Arduino so that it recognizes the teensy board,  and make sure that your Arduino sketchbook location is pointing to the location where you just added the Safecast-Air firmware files on your local drive.

        * Connect the Teensy to your computer using a USB cable.

        ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/usb.png)
        
        * Launch the Arduino IDE application.
        * From the Arduino menu, select About Arduino.
        * You should see the following window with the Arduino 1.6.11 and Teensyduino 1.33 indicated at the top. This verifies that you are ready to configure the setup.

![](https://dl.dropboxusercontent.com/u/46299238/KitHub/about-arduino.png)

        * Browse to the location of your Safecast-Air-Master firmware download and select the firmware subfolder.
        * Go to **File | Open**, then navigate to the firmware/particulate_only subdirectory.  Select the particulate_only.ino file. 
        * Configure the settings for the Teensy board.
            * Go to **Tools | Board** and select the board type (Teensy 3.1/3.2). 
            * Go to **Tools | USB** Type and select the  USB type (Serial). 
            * Go to **Tools | CPU** Speed and select the CPU speed (72MHz). 
            * Go to **Tools | Port** and select the port associated with your Teensy 3.2 device, e.g. COM1 (Windows) or  /dev/ttyACM0 (Linux). 

            After you’ve finished the configuration, your Arduino Tools dropdown should look this:

            ![](https://dl.dropboxusercontent.com/u/46299238/KitHub/teensy-tools-menu.png)



