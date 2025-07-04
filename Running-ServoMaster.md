See [here](https://github.com/ThePix/ServoMaster/wiki/Setting-up-the-Raspberry-Pi) for how to set up your RPi.

Assuming your virtual environment was called "pdmrs" and your user name is "user", you first need to go into that virtual environment - if you have not already - and then change to that directory.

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


### Automatic Startup

Generally you want the program to start when the RPi is turned on.

_Replace "user" with your user name (the name of the folder) in these instructions._

There are any number of ways of ding this on RPi, and most will not work. If you have a recent download of the OS (from 2025), you should be running labwc and Wayland. To check, at a command prompt, do "lxtask" to bring up ther task manager, and see if lablx is listed. If it is, you are good to go. If not, you are on your own - or download a more recent version of the OS (updating/upgrading does not seem to be enough).

Create a new file called "autostart" (no extension) in `home/user/.config/labwc` (you need to turn on showing hidden files to find the folder), and in it add a single line:

. /home/user/servo_start.sh

This will have a shell script run on start up, so now we need to create the shell program. Fire up your programming editor (I use Geany), and put in these lines:

```
#!/bin/bash
echo "Starting up" >> /home/user/servo_log.txt
date >> /home/user/servo_log.txt
. pdmrs/bin/activate >> /home/user/servo_log.txt
cd pdmrs # >> /home/user/servo_log.txt
python servo.py >> /home/user/servo_log.txt
echo "Done" >> /home/user/servo_log.txt
date >> /home/user/servo_log.txt
echo "-------------------------------------------------" >> /home/user/servo_log.txt
```

In case you are wondering, the first line tells the RPi what sort of file this is. The next two write to a log file, then we activate the virtual environment, change to that directory, and fire up the program. The last lines are writing to the log file again. Note that output from ServoMaster also goes to the log file.

Save it as "start.sh" in your home directory, "home/user". Back at the command prompt, we need to change the permissions to allow it to be executed.

```
sudo chmod +x servo_start.sh
```

At this point you might want to check it works, so try:

```
./servo_start.sh
```

If all is well the program started. Now try rebootinmg, and see if it starts.