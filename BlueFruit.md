# BLE with BlueFruit
The clock master board (tinyK22) can be equipped with a Adafruit LE SPI Friend (https://www.adafruit.com/product/2633).
If installed and enabled in the master firmware, you can control the clock with an Android or iPhone device.

## Firmware
To enable support for BLE, you have to enable this in the firmware in `platform.h`:
```
#define PL_CONFIG_USE_BLE (1) /* if using Adafruit BLE module */
```
With this, additional commands are availble in the shell:
```
ble                       ; Group of Adafruit BLE commands
  help|status             ; Print help or status information
  factoryreset            ; Sends AT+FACTORYRESET
  cmd <AT command>        ; Send an AT command, e.g ATI
bleuart                   ; Group of Adafruit BLE UART commands
  help|status             ; Print help or status information
  enable                  ; Enable BLE UART
  disable                 ; Disable BLE UART
  tx <string>             ; Send string
```

## Mobile Phone Application
Install the 'Bluefruit LE Connect for iOS and Android' on your mobile phone. 
See https://learn.adafruit.com/bluefruit-le-connect/ios-setup.

## Connect
To connect to the BLE module, start your mobile application.
Connect to the `Adafruit Bluefruit LE`:

[[/images/ble_connect.png|BLE Connect]]


## Modules
From the available modules, the module `Controller` is used to contol the position of the hands. With `UART` you have a shell interface to the master. With the 'Color Picker' the color of the hands can be changed.

[[/images/ble_modules.png|BLE Modules]]

## Module Controller: Control Pad
Select the `Controller` module, then choos `Control Pad`:

[[/images/ble_controller_modules.png|BLE Controler Modules]]

In the control pad, the button have the following meaning:
- up: shell command `matrix hour 12`
- down: shell command `matrix hour 6`
- left: shell command `matrix hour 9`
- right: shell command `matrix hour 3`
- 1: shell command `clock park toggle`
- 2: shell command `intermezzo toggle`
- 3: not implemented
- 4: not implemented

[[/images/ble_control_pad.png|BLE Control Pads]]

## Module Controller: Color Picker
Select the `Controller` module, then choos `Color Picker` to change the hand color.

[[/images/ble_color_picker.png|BLE Color Picker]]

## Shell
To acces the shell interface, use the `UART` module.
Then you can send commands like `help` or `status` as if you would be connected over USB to the master controller.

[[/images/ble_text.png|BLE UART text]]

To disable the time stamps, configure the terminal settings:

[[/images/ble_terminal.png|BLE Terminal settings]]