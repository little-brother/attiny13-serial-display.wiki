This page is temporary.

## General
The main idea is to provide an easy way to output the console/terminal `bat`/`sh`-values to somewhere. The typical usage supposed to be 
```
Get CPU temp
Send data to Serial port
Wait 5s
Get Disk temp
Send data to Serial port
Wait 5s
Get system time
Send data to Serial port
Wait 5s
Return to start
```

## Usage
After you connect the micro-controller to PC, you should set up a serial port speed and then you can send a data.

```
# Windows
mode COM3 BAUD=115200 PARITY=n DATA=8
echo HELLO > COM3

# Linux
sudo chmod o+rw /dev/ttyS0
sudo stty -F /dev/ttyS0 115200

echo "HELLO" > /dev/ttyS0
# Use ttyUSB0 instead of ttyS0 if you are using an USB-UART adapter.
```

You can control a font by `@`-modifier. The next modifiers are available: `@0` - a full-size font 20x32px (default), `@1` - a narrow font 10x32px, `@2`/`@3`/`@4` - a small font 10x16px aligned to top/middle/bottom.<br>

![Example](https://github.com/little-brother/attiny13-serial-display/assets/20204037/e87b1504-67ba-4f83-9060-6e1d4134fa5a)<br>
_Example `@3CPU @066@3C`_

# Connect ATtiny13 to RS232-port
![RS232 to UART converter](https://github.com/little-brother/attiny13-serial-display/blob/main/images/RS232toUART.png)

# Connect ATtiny13 and SSD1306 display
![ATTiny13 and SSD1306 connections](https://github.com/little-brother/attiny13-serial-display/blob/main/images/ATtiny13-SDD1306.png)

