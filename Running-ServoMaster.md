See [here](https://github.com/ThePix/ServoMaster/wiki/Setting-up-the-Raspberry-Pi) for how to set up your RPi.

Assuming your virtual environment was called "pdmrs", you first need to go into that virtual environment - if you have not already - and then change to that directory.

```
source pdmrs/bin/activate
cd pdmrs
```

Then start the program by typing:

```
python servo.py
```

A window will appear, listing servos, as set up in the configuration file. Simply click the On/Off button to change the servo from the "off" position to the "one" position, and vice versa. To the right, the window will display the target angle of the servo, and the actual angle.

### First Time

If you have just downloaded the project from GitHub, it will be set to run offline, so it does not matter what boards are connected to the I2C bus - it will not do anything with them. But this has established that you can run the software and have the packages all there.

You will need to edit both e [configuration file](https://github.com/ThePix/ServoMaster/wiki/Configuration-file) and the [data file](https://github.com/ThePix/ServoMaster/wiki/Data-file) to be able to actually move a servo.


### Normal running

In normal running, the RPi will first check all the expected I2C boards are connected, and will stop if they are not.

If all is well, you should see a list of servos. You can adjust the target angle of each using the Up and Down buttons. New values will only be saved to file if you the do _File - Save_!

If you have more servos that will fit on the screen, you can scroll through them via the Servo menu.

You can also display similar windows for buttons and for LEDs.

