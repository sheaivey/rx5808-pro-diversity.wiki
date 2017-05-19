This guide will walk you through flashing your diversity receiver using the release hexes. This is taken from the context of flashing the RealAcc clone, and needs expanded for other receivers.

# Requirements
* An FTDI breakout board, or Arduino Uno (or any with removable chip)
* An FTDI cable, or a bunch of pin jumper leads.
* [XLoader](http://russemotto.com/xloader/)
* [The latest non-bootloader release hex](https://github.com/sheaivey/rx5808-pro-diversity/releases)

# Quick Guide
1. Remove your receiver from your goggles.
2. Locate the FTDI pins on your receiver.
3. Hook up the FTDI pins to your FTDI breakout board or similiar.
4. Flash the non-bootloader hex using XLoader.

# Setting Up
Remove your receiver from your goggles before doing anything.

Locate the FTDI pins on your receiver and connect them to a breakout board or similar. You are looking for a set of pins named **RX**, **TX**, **5V**, **GND**, and **RESET**, possibly in any order. If your module doesn't already have pin headers, you may find it easier to connect if you solder some on.

[example image from RealAcc clone goes here]

### Using an FTDI Breakout Board
If you have a breakout board handy, you can connect the pins directly to your board as you would with other devices.

[insert breakout board picture here]

### Using an Arduino
If you don't have an FTDI breakout board, but you have an Arduino Uno (or any with a removable chip) lying around, you can remove the chip and connect the receiver to the matching pin headers.

[example of arduino connection here]

# Flashing

Flashing is super straight forward.

[image of xloader setup here]

1. Connect your FTDI device to your computer. The receiver should power on.
2. Load the hex into XLoader.
3. Select the correct COM port for your FTDI device.
4. Select [whatever device type the nano is?] as the device.
5. Hit upload!

XLoader should do its thing, the receiver will reboot, and the new firmware will be loaded. You can now plug the receiver back into your goggles.