Welcome to the ARM-test wiki!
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
