I2C is a protocol developed for communication between components inside a computer, and dates back to 1982. It standards for inter-intergrated circuit, and is usually pronounced eye-squared-cee. It essentially uses just two wires, one for signal data (SDA) and one for signal clock (SCL), though a ground and power are also present in our system. I found that servo boards respond to say they are connected without a ground an power, but will not actually do anything, so for a working system you do need all four wires.

The servo boards require further ground and power (at 5 V rather than 3.3 V I think)  to power the servos. The ground can be the same as the ground for the signal, but must be connected at both ends.

It is a master and slave system; one device is the "master" and in control - the Raspberry Pi. All other devices are "slaves", each with its own address, and responding to requests from the master. Addresses are limited to the range 0 to 127.

Components on the bus...

### Raspberry Pi

This is the master unit.

Pins are numbered from top left as you hold it with the USB connectors at the bottom. Pin 1 is power (the red wire in the image below), Pin 3 SDA (white), Pin 5 SCL (yellow) and pin 6 GND (black).

![IMG20240311101856](https://github.com/ThePix/ServoMaster/assets/9852110/d1731f77-f63b-4057-9f16-9e6589ed2e28)



### PCA 9685 Servo controller (0x40+)

Each one of these controls up to 16 servos. The addresses start at 0x40.

They require an additional 5 v supply to power the servos.


### LCD Display (0x20)

To display basic diagnostics. This was more useful when I was planning to use the Arduino. It has an address of 0x20. Check the I2C_LCD_driver.py file for this - make sure the bus number is correct, probably needs to be edited to 1.


### PCF8575 I/O Expander (0x20+)

For switches and lights on the control panel.

I/O pins are labelled from 0 to 7 on one side, and 11 to 17 on the other, but the latter is actually 8 to 15, with the last two pins on each side being VDD and GND.

Pins for input should be connected via a switch to GND; when polled the device will say if the switch is open or closed. This is 'light pull-up input' - and is set in the software.

For output, connect an LED, via a resistor, to VDD.

Note that the logic is the reverse of what you would expect. A switch closed is False, and open is True. Set an LED to False to turn it on. LEDs are latching - you only need to send a message once to set their state, they will stay the same until told not to. But the software handles all that.

Addresses start at 0x20, so the first coincides with the LCD.


### Multiplexer TCA9548A

This can be used to expand the number of servo controllers if required. I am hoping to avoid them, and so far the software cannot handle them. It is the number of I/Os that will be the issue here.


### UPS (0x42)

The UPS is to allow the Raspberry Pi to shut down gracefully when someone pulls the plug on the layout, which I anticipate happening two to four times a week! The software does not write to the SD card during normal operations (only when you do _File - Save_), so it is probably safe, but having a UPS to ensure it gets done right is better!

The battery back-up also communicates across the I2C bus, and is on address 0x42, so you need to avoid this address for the servo boards. This is coded but as yet untested. 

Note that this is for a [Waveshare USP Hat](https://www.waveshare.com/wiki/UPS_HAT). If you are using something else, you will need to downloaded the driver for it, then edit the code. Around line 43, instead of `import INA219` you need to import your new driver. Around line 800, in the "load_device" function, you will need to modify this line - hopefully just a case of replacing "INA219" with the name of the class in the driver.

```
ups_boards.append(INA219(addr=address))
```

You may also need to modify the section "HANDLE UPS" (around line 990) to use the right method names.

On the other hand, you might want to not bother with a UPS. The worst that will happen is the SD card is corrupted eventually, but I would guess that would take some time. If you have a couple of back-ups available at all times, it will be less hassle, and not that expensive.

Indeed, I found that the UPS continued to supply power to the I2C bus even after the Pi was shut down, and they eventually drained, and my feeling is that it will be more expensive in batteries than SD cards, so I have now abandoned the UPS.


### ACD ADS1115 (0x48+)

This is an analogue to digital convert that I might use with a light dependent resistor. For now it is just here for completeness.
