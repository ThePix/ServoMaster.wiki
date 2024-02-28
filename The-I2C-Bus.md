Components on the bus...

### PCA 9685 Servo controller (0x40+)

Each one of these controls up to 16 servos. The addresses start at 0x40.


### LCD Display

To display basic diagnostics. This was more useful when I was planning to use the Arduino. It has an address of 0x20


### PCF8575 I/O Expander

For switches and lights on the control panel.

I/O pins are labelled from 0 to 7 on one side, and 11 to 17 on the other, but the latter is actually 8 to 15, with the last two pins on each side being VDD and GND.

Pins for input should be connected via a switch to GND; when polled the device will say if the switch is open or closed. This is 'light pull-up input' - and is set in the software.

For output, connect an LED, via a resistor, to VDD.

Note that the logic is the reverse of what you would expect. A switch closed is False, and open is True. Set an LED to False to turn it on. LEDs are latching - you only need to send a message once to set their state, they will stay the same until told not to. But the software handles all that.

Addresses start at 0x20, so the first coincides with the LCD.


### Multiplexer TCA9548A

This can be used to expand the number of servo controllers if required. I am hoping to avoid them, and so far the software cannot handle them. It is the number of I/Os that will be the issue here.


### UPS

The battery back-up also communicates across the I2C bus, and I think is on address 0x42, so you need to avoid this address for the servo boards. This is coded but as yet untested.




