Welcome to the ARM-test wiki!
# DAPLink

Welcome to the ARM Mbed DAPLink free and open-source software project!

DAPLink (Debug Access Port Link) is a versatile solution that allows rapid development of ARM-based embedded systems at no cost. It acts as a bridge between the target MCU (Micro-Controller Unit) and the host SDK (Software Development Kit). Using a single USB connection, DAPLink provides developers with:

* drag-and-drop firmware programming (flashing)
* Cortex Micro-Controller Software Interface Standard - Debug Access Port (CMSIS-DAP) based debugging
* easy interaction with the target over Virtual-COM-Port based Universal Asynchronous Receiver-Transmitter (UART)

More features are planned and will roll out gradually as the project constantly evolves and matures. The development of DAPLink is coordinated by [ARM](https://www.arm.com/), supported by numerous hardware vendors and the open-source community around the world. DAPLink supersedes the [CMSIS-DAP](https://os.mbed.com/handbook/CMSIS-DAP "Mbed CMSIS-DAP interface firmware") project. You are free to innovate, create and contribute. Enjoy!

The official DAPLink Project Website and GitHub Repository is located at 
[DAPLink](https://github.com/mbedmicro/DAPLink).

## Overview

DAPLink is a platform-independent firmware project created for advanced and rapid development of an ARM-based embedded systems. DAPLink firmware is often featured on development boards, residing in a tiny circuit for USB flashing and debugging. Developers can also create their onw boards because DAPLink can be cross-compiled to run on a different ARM MCU chips. In any case, DAPLink is your best friend when it comes to efficient embedded system development.

The DAPLink debug board connects to any PC over a standard USB port. At the same time it also connects to the target CPU using a dedicated Hardware Interface Circuit (HIC) physical connection. The HIC connection provides Joint Test Action Group (JTAG) or Serial Wire Debug (SWD), UART and other signals 
necessary for various development tasks such as memory programming, internal access or debugging.

DAPLink has adopted industry standards to bring users a painless out of the box experience. With a single USB connection, it provides several virtual function-specific devices, which you can use all at the same time:
* **USB MSC** or **UMS** provides firmware flashing, from a computer to USB-Disk like copy, with a single file drag&drop operation.
* **USB CDC** provides logging, tracing, or terminal interaction with Target MCU UART over USB Virtual-COM-Port.
* **USB HID** provides debugging in accordance to CMSIS-DAP standard.

There are different Host Tools / IDE / SDK that allows you to work with favorite ARM CPU using DAPLink from your Personal Computer. It is not only possible to upload new firmware to a target board with a simple file copy-paste, but you can also talk over terminal with the board, or search for bugs and improvements using live debug session tracing step by step source code and/or assembly execution on a remote electronic board just as it was local software. In case you did not choose your favorite SDK yet please consider:

* ARM mbedOS SDK+IDE (Free both Online and Offline).
* Keil uVision IDE (Commercial).
* IAR Embedded Workbench IDE (Commercial).
* GNU/BSD Free-and-Open-Source-Software utilities (Eclipse, pyOCD, GNU ARM Embedded Toolchain, etc).

## Architecture

As stated in the Overview section above, the DAPLink is a platform-independent firmware project created to allow free and rapid from-scratch development of the ARM CPU based embedded systems and devices. Generic DAPLink Architecture within its common environment are presented on a diagram below.

## Releases

This Open-Source repository provides a source code for different variations of DAPLink implementation, along with boards configuration, documentation, build scripts, and testing framework. For most users only the final result of our work is important, therefore precompiled-binary-ready-for-use images are provided in a form of Release Package

Firmware image files are named in a manner that allows unique identification of the RELEASE, HIC, BOARD, TARGET, so you will easily know what firmware image matches your hardware.

You can download Release Packages navigating to RELEASES link located at the top of the project website. Release Package will allso contain Release Notes with useful and important information on new features, bugfixes, problems and solutions, therefore it is usually good idea to read them before firmware upgrade your DAPLink.

Each Release has its own unique incremental build number as well as build ID. Release usually contains new fetures or bug fixes. Sometimes, unfortunately, a bug can be identified after release has been made. In that case a standalone bugfix can be applied for affected boards. Standalone bugfixes are released after careful consideration, once reported, verified and fixed. Both quarterly and bugfix releases will result in the build number being incremented.

**Please note that products that are shipped or advertied to be compatible with DAPLink should provide detailed and board specific instructions on how to upgrade firmware using Release Packages from this website.**

## Compatibility

There are numerous different ARM MCU based Hardware Interface Circuits (HIC) that DAPLink firmware already operates on. As mentioned above these Debug Circuits can be standalone or embedded onto a bigger board (development kit or final product). Below is a list of devices known to be Compatible with DAPLink:

* Segger J-Link OB (Atmel SAM3U)
* Maxim Epsilon (MAX32550) - coming soon
* NXP OpenSDA
* NXP Link based on LPC11U35 or LPC4322

Vendors are encouraged and free to add their new boards and devices to support DAPLink!

## Development

If you are interested in development of DAPLink, please keep in mind that first you need to sign the Contributor Agreement.

If you find a bug, want to send a patch, have an improvement idea, please contact project developers using Project Issue Tracker link located at the top of the project website.
