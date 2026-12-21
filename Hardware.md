This part describes the hardware.

# Shared project on PCBway
The hardware is available in shared projects on PCBWay including the BOM, so you can ask for an assembly quote.
- [MCU Board](https://www.pcbway.com/project/shareproject/MetaClockClock_MCU_Board.htm)
- [MotorBoard](https://www.pcbway.com/project/shareproject/MetaClockClock_Motor_Board__Satellite_.html)
- [LED Ring Board](https://www.pcbway.com/project/shareproject/MetaClockClock_LED_Ring.html)
- [Master tinyK22 Board](https://www.pcbway.com/project/shareproject/MetaClockClock_Master_tinyK22.html)
- [tinyK22 Board](https://www.pcbway.com/project/shareproject/TinyK22_V1_3.html), BOM and ordering instruction on [GitHub](https://github.com/ErichStyger/mcuoneclipse/tree/master/tinyK22/V1.3).

# Connection between Motor PCB and MCU PCB
Because of an error in the layout of the StepperClockK02  (V1.4, V1.5), the B3-B4 and A3-A4 pins on the connector are swapped and not in the right order.
With this, the motors are turning with some extra noise. This can be solved with a workaround:
When wiring the Motor PCB with the MCU PCB, swap the x3-x4 pins in the cable, as shown in the image below.
Do this for both connections (Motor 3o and Motor 2i).
[[/images/Motor_Swap_Cables.png|Connection between Motor and MCU Board]]

Note: there is now a V1.3 of the motor PCB which has the pins swapped on the motor PCB, so you don't need to swap the cable wires in that case.

The new V1.3 version is available on PCBWay: [[https://www.pcbway.com/project/shareproject/MetaClockClock_Motor_Board_Satellite_V1_3_c0fa3269.html]]

# Master
You need a master to control all the clocks. It is possible to use the NXP LPC845-BRK with breadboard components, but this one will quickly run out of FLASH and RAM.
The tinyK22 Master board is recommended as it has more FLASH and RAM. It is compatible with the NXP FRDM-K22F Board.

# Buttons
There is optional support for push buttons. This allows to configure the system without USB or wireless connection.

# LPC845-BRK User Button
On the LPC845-BRK there is a 'user button'. See white button on the image below:
[[https://mcuoneclipse.files.wordpress.com/2019/01/lpc845-brk-board-components.png|LPC845-BRK]]

See [Unboxing the NXP LPC845-BRK Board](https://mcuoneclipse.com/2019/01/31/unboxing-the-nxp-lpc845-brk-board/) for details about the board.
This button can be used if the `PL_CONFIG_HAS_BUTTONS` is enabled:
- short press: toggles the clock on or off
- long press: toggles the clock parking (on or off)

## Navigation Switch
The firmware supports a '7-way' navigation switch with `up`, `down`, `left`, `right`, `middle`, `set` and `reset`.
[[/images/NavSwitch.png|7-Way Navigation Switch]]

Such breakout boards are available on [Alixpress](https://www.aliexpress.com/item/32973685495.html) and other vendors. 

To support the navigation switch both `PL_CONFIG_HAS_BUTTONS` and `PL_CONFIG_HAS_SWITCH_7WAY` needs to be enabled.
Below is the default connection of the pins. See the file `buttons_config.h` for the actual pin assignments.

[[/images/NavSwitchLPC845Connection.png|7-Way Navigation Switch connection to LPC845-BRK]]

The switch is used to set the time on the clock:
- `RST`: enter change mode and disables clock. Cursor is on the minute (right-most digit)
- `LFT`: move cursor to the digit on the left, will wrap-around
- `RHT`: move cursor to the digit on the right, will wrap-around
- `UP`: increase digit
- `DWN`: decrease digit
- `MID`: no functionality
- `SET`: store time and enable clock

# Realtime Clock Breakout Board
To keep the time/date a battery buffered RTC breakout board can be used.
[[/images/RTC.png|RTC Breakout Board]]

# RS-485 Breakout
The Sparkfun RS-485 Breakout board needs to be modified with resitors, see [Behind the Canvas: Making of “60 Billion Lights](https://mcuoneclipse.com/2020/06/07/behind-the-canvas-making-of-60-billion-lights/).
[[https://mcuoneclipse.files.wordpress.com/2019/12/sparkfun-rs-485-breakout-board-with-pull-up-and-pull-down.png|RS-485 Breakout Board]]

