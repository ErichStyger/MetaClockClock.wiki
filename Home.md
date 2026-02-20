Welcome to the MetaClockClock wiki!

A MetaClockClock is a set of individual analog 'clocks' which use their hands to display information or interesting animation patterns.
The clock units can be freely arranged and combined for smaller or larger installation.


# Articles and Videos
To get familiar with the project, have a look at the articles and videos below:
- [New MetaClockClock: Combining Art and Technology in Clocks](https://mcuoneclipse.com/2025/08/03/new-metaclockclock-combining-art-and-technology-in-clocks/)
- [“60 Billion Lights”: 2400 RGB LEDs and 120 Stepper Motors hiding behind Canvas Art](https://mcuoneclipse.com/2020/05/24/60-billion-lights-2400-rgb-leds-and-120-stepper-motors-hiding-behind-canvas-art/)
- [Behind the Canvas: Making of “60 Billion Lights”](https://mcuoneclipse.com/2020/06/07/behind-the-canvas-making-of-60-billion-lights/)
- [New (round) Version](https://mcuoneclipse.com/2020/07/19/new-version/)
- [New MetaClockClock V3 finished with 60 Clocks](https://mcuoneclipse.com/2020/12/26/new-metaclockclock-v3-finished-with-60-clocks/)
- [MetaClockClock V4 for the Year 2021](https://mcuoneclipse.com/2021/01/01/metaclockclock-v4-for-the-year-2021/)
- [MetaClockClock Build Instructions](https://mcuoneclipse.com/2021/03/13/metaclockclock-build-instructions/)

[[/images/1946.jpg|60 clock version]]

# BLE
For Bluetooth-Low-Energy (BLE) connection, see [BlueFruit page](BlueFruit) page.

# Hardware
Please see the [Hardware page](Hardware) page for:
- Ordering PCBs
- Wiring connection between MCU and Motor board
- Using LPC845-BRK as a master
- Adding push buttons to change time/etc
- Using hardware RTC (Realtime Clock)
- Connecting to RS-485 with the Sparkfun breakout board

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

[[/images/RTT_Help_Output.png|RTT Help Output]]

Type `status` to list the status for each module.
Each module commands can have the module name pre-fix. For example `matrix help` lists the commands for the matrix module.

[[/images/RTT_Matrix_Help_Output.png|RTT matrix help Output]]


# Configuration
Each project has a 'platform.h' which is used to configure the project.
- Board: `PL_CONFIG_BOARD_ID` defines the board used.
- Matrix Configuration: `PL_MATRIX_CONFIG_IS_?x?`, currently `1x1`, `8x3` and `12x5` are supported.
- The master board and each clock board has a unique RS-485 address. 
The addresses based on the matrix configuration are in `ClockCommon/matrixconfig.h`.

# RS-485 Address
Each board needs a unique address. The currently assigned address is displayed with `rs status`.

[[/images/RTT_rs_status.png|RTT rs status]]

The `rs` module offers the `rs addr` command to set the address, e.g. with `rs addr 0x62`.

[[/images/RTT_rs_help.png|RTT rs help]]

The address gets permanently stored in the non-volatile memory (FLASH). Use `nvmc status` to show the currently stored values.

The address `0x0` is reserved as broadcast address and shall not be used on any board. The master board usually has the address `0x1`.

# RS-485 Communication
Using `rs sendcmd` it is possible to send commands from one board to another. In the example below the `rs help` and `rs status` status commands to the board with the address `0x62`.

[[/images/RS485_sending_commands.png|Sending RS-485 commands]]


# Testing Motors
For new boards it make sense to test if the motors are working properly. Do this for each motor.
- Make sure that the motors are powered if having a motor on/off switch (present on the K02 clock boards) with `matrix motor on`.
- Move a motor for example with the `matrix r` relative move command. The command uses a coordinate system (x, y, z) for each motor. For example `matrix r 0 0 0 90 2 sh` moves the motor at coordinate (0,0,0) (first motor, top hand) by 90 degrees with a delay of 0 and `sh` acceleration mode.
- Test each motor (by default motors are organized in x direction), so the LPC845 4-clock board has following coordinates:
  - Motor 0: `0 0 0`, `0 0 1`
  - Motor 1: `1 0 0`, `1 0 1`
  - Motor 2: `2 0 0`, `2 0 1`
  - Motor 3: `3 0 0`, `3 0 1`

# Calibrating Clock Hands
The software has a way to find and calibrate the 12-o-clock position. For this the hall sensors and magnets on each hand are used.
- Move the hands by hand to the 12-o-clock position.
- Execute the following command in the RTT/Shell:
`matrix offs 12`
- This moves both hands counter-clockwise to the magnet position, stores the offset in flash and then moves the hands back to the 12-o-clock position

The offsets gets permanently stored in the non-volatile memory (FLASH). Use `nvmc status` to show the currently stored values.


# NVMC Configuration
Each project/board has a NVMC (non-volatile memory configuration) in FLASH. This area is located at the end of the FLASH area and is not overwritten if you flash a new firmware.
The flash area has a version number. The ability to migrate the configuration area from an old version to a new version is currently not implemented.
So you have to migrate the data from an earlier version the following way:
- display the current values with
`nvmc status`
- initialize the area:
`nvmc init`
- then set again the old values using the `nvmc` or ohter commands, e.g.
`rs addr 0x12`


# LPC845-BRK Master
The LPC845-BRK offers a serial connection to the board. Use a terminal program (e.g. Termite or PutTTY) and connect to the board using 115200 baud with the correct COM port on your system.

[[/images/LPC845-BRK_Master_Terminal.png|Termite Terminal Connection to the LPC845-BRK Master board]]

Use the `McuTimeDate` commands to set the RTC (Real-Time Clock).
