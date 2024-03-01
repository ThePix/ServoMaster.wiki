This software is designed to run on a Raspberry Pi, communicating with devices across an I2C bus.

It is designed to be run without a screen in normal operation, but with a screen connected when setting up and trouble-shooting. This screen shot is actually when it was off-line (and on Windows) but shows how it looks.

![servo_screen](https://github.com/ThePix/ServoMaster/assets/9852110/685a75b1-2c8d-4d17-8e18-fb407a926fe4)

The main window handles servos, but you can open two others to handle buttons and LEDs. The command line provides logging information (it does not log to disk as the Raspberry Pi uses SD cards rather than hard driuves, and they have limited write-life).