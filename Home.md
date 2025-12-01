This software is designed to run on a Raspberry Pi, communicating with devices across an I2C bus.

It is designed to be run without a screen in normal operation, but with a screen connected when setting up and trouble-shooting. This screen shot is actually when it was off-line (and on Windows) but shows how it looks. [A later revision gives you a track diagram, which looks rather better!]

![servo_screen](https://github.com/ThePix/ServoMaster/assets/9852110/685a75b1-2c8d-4d17-8e18-fb407a926fe4)

The main window handles servos, but you can open two others to handle buttons, indicator LEDs, flashing LEDs and a trackplan. The command line provides logging information (it does not log to disk as the Raspberry Pi uses SD cards rather than hard drives, and they have limited write-life).

To use:

* set up your [Raspberry Pi](https://github.com/ThePix/ServoMaster/wiki/Setting-up-the-Raspberry-Pi)
* set up the [devices on the I2C bus](https://github.com/ThePix/ServoMaster/wiki/The-I2C-Bus)
* edit the [configuration file](https://github.com/ThePix/ServoMaster/wiki/Configuration-file) to set various runtime options, 
* edit the [data file](https://github.com/ThePix/ServoMaster/wiki/Data-file) to tell the program what servos you are using, etc.
* optionally add a [trackplan](https://github.com/ThePix/ServoMaster/wiki/TrackPlan)
* [run the software](https://github.com/ThePix/ServoMaster/wiki/Running-ServoMaster)

You might also be interested in [how the code actually works](https://github.com/ThePix/ServoMaster/wiki/The-Code).