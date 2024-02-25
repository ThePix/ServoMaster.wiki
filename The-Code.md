There are three loops that run concurrently; each running in its own thread. One handles command line commands, and I wrote that before there was a GUI. Arguably it does not do much, and I will not discuss it much further.

Another loop handles input from the User Interface. This uses a standard Python library called tkinter. The basic idea is that clicking a button or selecting a menu item invokes a function.

Both the GUI and the command line communicate with the main loop through a dictionary called "req" (short for request). When they want something to happen, they set `req['action']` to some value. The main loop notes that, does the action, and then sets if to `False`.


### Servo Control

Servos are controlled via the `Servo` class. Each instance of the class has a target angle, a current angle, an on angle and an off angle.

When the operator requests that points change, the target angle is set to either the on angle or the off angle.

Another section of the loop compares the target angle to the current angle. If they are different, it adds (or subtracts) an increment to get nearer to the target. The size of the increment depends on the elapsed time since the last loop, the speed of the servo and the TIME_FACTOR constant.

The `Servo` class also has a "moving" attribute. If the current angle has to be changed and "moving" is `False`, moving gets set to `True`, and all associated LEDs are turned off. If the current angle has NOT been changed and "moving" is `True`, "moving" gets set to `False`, and the relevant LEDs are turned on.


### Command line arguments

Start the program by typing `python servo.py`. You can add a further argument to turn off the GUI; `python servo.py headless`. This might make it faster and more reliable, but you may not notice any difference.


### Sections

To make it easier to explain here, the code is split into sections, with long lines of hashes between each section.


### Section 1: Constants

The first section is some configuration constants.

If `ON_LINE` is `False`, the program will not try to connect to the I2C bus - useful when developing he GUI. Obviously, set to `True` ifyou want to actually move servos!

If `QUIT_WITHOUT_CONFIRM` is `True` the program will not ask you to confirm before quitting. Again, this is useful when developing, but should usually be `False`. `REPORT_SERVO_SWITCHING` is also useful to set to `True` during development.

The `TIME_FACTOR` allows you to speed up or slow down all points at the same time.

The GUI will show a set number of servos at one time. This is controlled with NUMBER_OF_ROWS; see what works with your screen. You can move back and forth through the list; set INCREMENT to the number to move by. Buttons and LEDs use the same numbers.


### Imports

Importing various Python libraries.


### Classes

The next sections create classes; class names may seem odd, I had to avoid clashes with existing names in both CircuitPython and tkinter. There are classes that represent servos, LEDs (called Telltale) and buttons. There is some commonality between LEDs and buttons, and that is in a super-class called IOPin.

Points can be "on" or "off". The "off" position is assumed to be the normal position, which could be left or right.

A servo can be operated by multiple buttons and can be linked to multiple LEDs. Conversely buttons and LEDs can be linked to multiple servo. To track all that, and whether they relate to the on or off position, each button and LED has a on_servo array and an off_servo array, and servos have on_button, off_button, on_leds and off_leds.

Each class has a static "create" method, which is used to load data from file. It then has a contructor, "__init__" and other class methods.


### Initialising

After classes are defined, the next section initalises some globals - most lists of things.


### Saving and Loading

The next section is about saving to and loading from file. There is a "save" function that is used elsewhere, then the code to load.

Data is saved to and loaded from a single file, "servo.txt".

The file is read line-by-line, and each line interpreted based on the first letter or so - an "s", for example, indicates a servo. Buttons and LEDs are assuming to relate to the last servo listed.

Note that board addresses are in hex, other numbers are not! It does some checks on loading, but aimed at spotting bad connections, etc.
It does not check for repeated addresses or stuff like that.

Here is a simple example. The first four lines set up I2C boards; two for servos on )x40 and 0x41, an I/O board on 0x24 and an LCD on 0x20.

The next five lines set up a servo; it is on the first board, and the first pin (both count from zero!). It has a speed of 1000, and moves from 0 to 170 degrees. It is called "station west".

It is turned on by the button on I/O board 0, pin 1, and off by the button on I/O board 0, pin 2. When on, the LED on I/O board 0, pin 12 will be lit, and when off the LED on I/O board 0, pin 13 will be lit (when moving neither will be lit).

```
S0x40
S0x41
IO0x24
LCD0x20

s 0.0, 1000, 0, 170, station west
b on 0.1
b off 0.2
l on 0.12
l off 0.13

s 0.1, 3000, 30, 120, servo 2
b on 0.3
b off 0.4
l on 0.14
l off 0.15

s 0.3, 1000, 0, 90, number 3
b on 0.3
b off 0.4

s 0.1, 1000, 0, 170, 
b on 0.5
b off 0.6

s 0.2, 4000, 170, 0, five

s 0.3, 4000, 0, 30, six
```

### Section: Command line

The next section handles command line input.


### Section: Main loop

Then there is the main loop. This is the heart of the code, the bit that actually reads input, moves servos and lights LEDs. The loop will run dozens of times a second. First it checks how much time has elapsed since the last loop. Then it checks button states. Next it handles requests from the command line and GUI, before finally sorting the servos.


### Section: Threading

The next section handles threads. Threads are how computers multi-task. One thread waits for user input onthe command line, one for user input from the GUI, and one does the work.


### Section: Gui

Finally, the last section handles the user interface.