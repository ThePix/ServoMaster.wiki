The software is designed to run in two modes, "diagnostic" and "headless". 


### Headless

Headless means without a monitor attached; this is how it will normally be used. Operators will press physical buttons to move servos. You can start the program in headless mode with:

```
python servo.py headless
```

It is better, however, to set the Raspberry Pi to do this on start-up.

You can terminate headless mode by typing an "x" at the command prompt and pressing ENTER.


### Diagnostic

In diagnostic mode, a monitor, mouse and keyboard should be connected. Start it by typing:

```
python servo.py
```

A window will appear, listing servos, as set up in the configuration file. Simply click the On/Off button to change the servo from the "off" position to the "one" position, and vice versa. To the right, the window will display the target angle of the servo, and the actual angle.

You can adjust the target angle using the Up and Down buttons. New values will only be saved to file if you the do File - Save!

If you have more servos that will fit on the screen, you can scroll through them via the Servo menu.

You can also display similar windows for buttons and for LEDs.

