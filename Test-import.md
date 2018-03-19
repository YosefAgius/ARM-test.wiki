Please complete the following test. You have seven calendar days from the moment you get it. Please let us know if you've gone on holiday or need more time for any other reason.

Note: Don't worry if you don't know Markdown formatting; we're testing the writing, not the formatting.

# Part 1

Please explain how to get pictures from a digital camera (any type you like) to a computer (whichever one you happen to have).

This task shouldn't take more than two hours.
# Panasonic Lumix Camera

## Connecting to your PC (Windows XP, Windows Vista and Windows 7)

### General

There are two methods you can use to transfer pictures (or videos) from your camera to your PC:

1. You can connect your camera to your PC using the included USB cable. 
2. You can remove the SD card from your camera and insert it into your PC’s SD card reader.

### Method 1 – Using the included USB cable

To connect your camera to your PC using the included USB cable, proceed as follows:
1.	Place the camera onto a clean non-abrasive surface with the LCD monitor facing up towards you.
2.	Turn the camera on using the ON/OFF button.
3.	Open the small AV OUT/DIGITAL port hinged cover on the lower right side of the camera.
4.	Turn the PC on.

**CAUTION : Using USB cables other than the one supplied can cause malfunction. Only use the supplied USB cable.
Care must be taken when inserting and removing the cable connectors. Always plug the connectors straight in or straight out. The connectors can become damaged if inserted or removed at angles.**

5.	Connect the USB cable to the PC and the camera AV OUT/DIGITAL port taking care to align the marks.
6.	Use the ?/? cursor buttons to select “PC” on the LCD monitor and then press the MENU/SET button.
7.	The camera will appear as a drive on your PC.
8.	Select “This PC” from the File Explorer.
9.	Select the drive representing your camera.
10.	Select the “DCIM” folder to access the SD card in the camera containing your photos and videos.
11.	Select the folder containing the photos or videos you wish to transfer to your PC.

**NOTE : The camera will store each photo/video session in a folder with the date of the session as the folder title for easy identification.**

12.	Drag and drop photos/videos to the desired location(s) on your PC.
13.	When you are finished transferring your photos/videos, right click the drive representing your camera and select “Eject” from the menu.
14.	Unplug the USB cable from the PC and the camera.
15.	Close the AV OUT/DIGITAL hinged cover.
16.	Turn the camera off using the ON/OFF button.

### Method 2 – Using the removable SD Card

To transfer photos/videos directly from the camera’s removable SD card to your PC, proceed as follows:
1.	Place the camera onto a clean non-abrasive surface with the LCD monitor facing up towards you.

**CAUTION : Removing the SD card before the “LUMIX” logo on the LCD monitor has cleared may cause the camera to malfunction and the SD card itself may be damaged.**

2.	Ensure that the camera is turned off and “LUMIX” logo on the LCD monitor has cleared.

**NOTE : The MEMORY CARD/BATTERY door is located on the right side of the bottom edge of the camera.**

3.	Slide the MEMORY CARD/BATTERY door release lever in the “OPEN” direction as indicated by the arrow.
4.	Open the MEMORY CARD/BATTERY door.
5.	Gently push the card in until the spring latch clicks and the SD card pops out slightly.
6.	Slowly withdraw the SD card from the camera.
7.	Turn your PC on.
8.	Carefully insert the SD card into the SD card slot on your PC with moderate force until the spring latch catches.

**CAUTION : The PC may not support SDXC Memory Cards. A message prompting you to format the SD card may appear. Doing so will erase all photos and videos on the SD card. This option is not recommended. Visit http://panasonic.net/avc/sdcard/information/SDXC.html for more assistance.**

9.	The SD card will appear as a drive on your PC.
10.	Select “This PC” from the File Explorer.
11.	Select the drive representing your SD card.
12.	Select the “DCIM” folder to access your photos and videos.
13.	Select the folder containing the photos or videos you wish to transfer to your PC.

**NOTE : The camera will store each photo/video session in a folder with the date of the session as the folder title for easy identification.**

14.	Drag and drop photos/videos to the desired location(s) on your PC.
15.	When you are finished transferring your photos/videos, right click the drive representing your SD card and select “Eject” from the menu.
16.	Gently push the card in until the spring latch clicks and the SD card pops out slightly.
17.	Slowly withdraw the SD card from the PC.
18.	Insert the SD card back into the camera’s SD card slot with moderate force until the spring latch catches.
19.	Close the MEMORY CARD/BATTERY door and slide the release lever into the “LOCK” position as indicated by the arrows.
# Part 2.

Please edit the following text. Feel free to leave questions and comments (please specify who you expect to answer them).

This task shouldn't take more than two hours.

****

# DAPLink

Welcome to the ARM Mbed DAPLink free and open-source software project!

The Coresight Debug Access Link (DAPLink) is a versatile solution that allows rapid development of ARM Mbed enabled systems at no cost. It acts as a bridge between the target Micro-Controller Unit (MCU) and the host Software Development Kit (SDK). Using a single USB connection, DAPLink provides developers with:

* drag and drop firmware programming (flashing)
* Cortex Micro-Controller Software Interface Standard - Coresight Debug Access Port (CMSIS-DAP) based debugging
* easy interaction with the target over Virtual-COM-Port based Universal Asynchronous Receiver-Transmitter (UART)

More features are planned and will roll out gradually as the project constantly evolves and matures. The development of DAPLink is coordinated by [ARM](https://www.arm.com/) with the support of numerous hardware vendors and the open-source community around the world. DAPLink supersedes the [CMSIS-DAP](https://os.mbed.com/handbook/CMSIS-DAP "Mbed CMSIS-DAP interface firmware") project. Developers are free to innovate, create and contribute. Enjoy!

The official DAPLink Project Website and GitHub Repository is located at 
[DAPLink](https://github.com/mbedmicro/DAPLink).

## Overview

DAPLink is a platform-independent firmware project created for advanced and rapid development of an ARM Mbed enabled systems. DAPLink firmware is often featured on development boards, residing in a tiny circuit for USB flashing and debugging. Developers can also create their own boards because DAPLink can be cross-compiled to run on a different ARM MCU chips. In any case, DAPLink is your best friend when it comes to efficient embedded system development.

The DAPLink debug board connects to any computer using a standard USB port. At the same time it also connects to the target MCU using a dedicated Hardware Interface Circuit (HIC) physical connection. The HIC connection provides Joint Test Action Group (JTAG) or Serial Wire Debug (SWD), UART and other signals necessary for various development tasks such as memory programming, internal access or debugging.

DAPLink has adopted industry standards to bring users a painless out of the box experience. With a single USB connection, it provides several virtual functions which can be utilized simultaneously:

* **USB Mass Storage Class (MSC)** or **USB Mass Storage (UMS)** provides firmware flashing from a PC to a USB thumb drive  with a single file drag and drop operation.
* **USB Communication Device Class (CDC)** provides logging, tracing or computer interaction with the target MCU UART over a USB Virtual-COM-Port.
* **USB Human Interface Device Class (HID)** provides debugging in accordance with the CMSIS-DAP standard.

There are different host tools, Integrated Developers Environment (IDE) and SDK that allow users to work with their favorite ARM Mbed enabled board using DAPLink and a computer. It is possible to:

* upload new firmware to a target board with a simple file drag and drop
* users can interact with the board through the computer connection
* search for bugs and improvements using live debug sessions to trace source code step by step from assembly to execution on a remote electronic board

There are several HID toolchains worth considering:

* ARM Mbed OS SDK+IDE (Free both Online and Offline)
* Keil uVision IDE (Commercial)
* IAR Embedded Workbench IDE (Commercial)
* GNU/BSD free and open-source software utilities (Eclipse, pyOCD, GNU ARM Embedded Toolchain, etc.)

## Architecture

As stated in the Overview section above, the DAPLink is a platform-independent firmware project created to allow free and rapid development of the ARM Mbed enabled systems and devices. The diagram below represents the architecture of a typical DAPLink environment.

**Place Holder**

## Releases

This open-source repository provides various source codes for different variations of DAPLink implementation, along with board configurations, documentation, build scripts and testing frameworks. For most users, only the final result of our work is important, therefore, ready for use compiled binary images are available as release packages.

Firmware image files are named in a manner that allows unique identification of the release, HIC, board and target. This eliminates ambiguity when matching firmware images to your hardware.

You can download release packages by navigating to the "Releases" link located at the top of the project website. The release package will also contain release notes with useful and important information on new features, bug fixes, problems and solutions. 

**Please note that it is recommended to read all the release notes before upgrading your DAPLink firmware.**

Each release has its own unique incremental build number as well as build ID. In the event that a bug is identified in a new release, a standalone bug fix can be applied to affected boards. Standalone bug fixes are only released after careful analysis of bug reports, verification of the issue and proven mitigation of the cause. Both standalone bug fixes and planned releases result in the build number being incremented.

**Please note that products that are shipped or advertised to be compatible with DAPLink should provide detailed and board specific instructions on how to upgrade firmware using release packages from this website.**

## Compatibility

There are numerous different ARM MCU based Hardware Interface Circuits (HIC) that DAPLink firmware already operates on. As mentioned above, these debug circuits can be standalone or embedded in larger more complex boards (development kit or final product). Below is a list of devices known to be compatible with DAPLink:

* Segger J-Link OB (Atmel SAM3U)
* Maxim Epsilon (MAX32550) - coming soon
* NXP OpenSDA
* NXP Link based on LPC11U35 or LPC4322

Vendors are encouraged to add their new boards and devices in support of DAPLink!

## Development

If you are interested in development of DAPLink, please make sure you read and sign the contributor agreement first.

If you find a bug, want to send a patch or have an improvement idea, please contact project developers using the "Project Issue Tracker" link located at the top of the project website.
