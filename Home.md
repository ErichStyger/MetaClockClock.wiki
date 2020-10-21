Welcome to the MetaClockClock wiki!

# Articles and Videos
To get familiar with the project, have a look at the articles and videos below:
- [“60 Billion Lights”: 2400 RGB LEDs and 120 Stepper Motors hiding behind Canvas Art](https://mcuoneclipse.com/2020/05/24/60-billion-lights-2400-rgb-leds-and-120-stepper-motors-hiding-behind-canvas-art/)
- [Behind the Canvas: Making of “60 Billion Lights”](https://mcuoneclipse.com/2020/06/07/behind-the-canvas-making-of-60-billion-lights/)
- [New Version](https://mcuoneclipse.com/2020/07/19/new-version/)


# Firmware Projects
The projects are using the NXP MCUXpresso IDE (Eclipse based, V11.2.0 or later) using the MCUXpresso SDK.
The projects have the necessary SDK data included, so there should be no need to install the SDKs.
- **Clone** the sources from git or download as zip file and extract them into a folder.
- **Import** the projects (e.g. Drag&Drop) into the IDE. Make sure you *link* to the projects.

Library:
The projects are using common files as a library
- **ClockCommon**: shared modules for clocks and master projects.
- **McuLib**: MCU library from [McuOnEclipse Library](https://github.com/ErichStyger/McuOnEclipseLibrary "McuOnEclipseLibrary").

There are two types of projects:
- **Clock**: controls one or up to four clocks. Can be used standalone or connected together with RS-485, controlled by a master board.
- **Master**: dedicated board which communicates with multiple clocks in a matrix organisation.

Clock Projects:
- **K02_64_Clock2**: round clock version using the Kinetis K02 64KByte Flash version, able to drive two clocks.
- **K02_128_Clock2**: same as the 64KByte version, but with 128 KByte Flash.

Master Master Projects:
- **LPC845_Master**: this is the project for the master (LPC845-BRK) board.
- **tinyK22_Master**: Master board using the tinyK22 with RTC and WS2812B interface.
 
# SEGGER RTT Settings
SEGGER RTT  (see [Using Segger Real-Time-Terminal](https://mcuoneclipse.com/2015/07/07/using-segger-real-time-terminal-rtt-with-eclipse/)) is a communication protocol over the SEGGER J-Link debugger connection. 
SEGGER offers tools to communicate using the Segger RTT Viewer.
Configure the SEGGER RTT connection as below:
- Connect to the correct device on your board
  - **LPC845M301** for LPC845 based boards (both master and clock boards).
  - **MK02FN128XXX12** or **MK02FN64XXX12** for Kinetis K02 based boards.
  - **MK22FN512XXX12** for tinyK22 based master board.
  
[[/images/RTT_Connection_Settings.png|RTT connection settings]]
- Sending: Send on Enter

[[/images/RTT_Send_Settings.png|RTT sending settings]]

# Shell
Using the SEGGER RTT it is possible to communicate with each board locally using an attached SEGGER J-Link.
Connect to the board using the SEGGER RTT Viewer and client and type `help` to get a list of available commands.
Type `status` to list the status for each module.
Each module commands can have the module name pre-fix. For example `matrix help` lists the commands for the matrix module.

# Configuration
Each project has a 'platform.h' which is used to configure the project.
- Board: `PL_CONFIG_BOARD_ID` defines the board used.
- Matrix Configuration: `PL_MATRIX_CONFIG_IS_?x?`, currently `1x1`, `8x3` and `12x5` are supported.
- The master board and each clock board has a unique RS-485 address. 
The addresses based on the matrix configuration are in `ClockCommon/matrixconfig.h`.

# Calibrating Clock Hands
The software has a way to find and calibrate the 12-o-clock position. For this the hall sensors and magnets on each hand are used.
- Move the hands by hand to the 12-o-clock position.
- Execute the following command in the RTT/Shell:
`matrix offs 12`
- This moves both hands counter-clockwise to the magnet position, stores the offset in flash and then moves the hands back to the 12-o-clock position
