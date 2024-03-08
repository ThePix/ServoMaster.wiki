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


#### Section 1: Configuration Constants

The first section is some configuration constants.

If `ON_LINE` is `False`, the program will not try to connect to the I2C bus - useful when developing he GUI. Obviously, set to `True` ifyou want to actually move servos!

If `QUIT_WITHOUT_CONFIRM` is `True` the program will not ask you to confirm before quitting. Again, this is useful when developing, but should usually be `False`. `REPORT_SERVO_SWITCHING` is also useful to set to `True` during development.

The `TIME_FACTOR` allows you to speed up or slow down all points at the same time.

The GUI will show a set number of servos at one time. This is controlled with NUMBER_OF_ROWS; see what works with your screen. You can move back and forth through the list; set INCREMENT to the number to move by. Buttons and LEDs use the same numbers.


#### Section 2: Python Imports

Importing various Python libraries.


#### Sections 3-8: Classes

The next sections create classes. There are classes that represent servos, LEDs and buttons. There is some commonality between LEDs and buttons, and that is in a super-class called IOPin. There is also some similarity between servos and flashers (mostly about saving and load with regards to comments), and that is in a super-class called Device.

Points can be "on" or "off". The "off" position is assumed to be the normal position, which could be left or right, high or low angle. They can also be in a centre position, which is bad hen running trains, but useful when setting up.

A servo can be operated by multiple buttons and can be linked to multiple LEDs. Conversely buttons and LEDs can be linked to multiple servo. To track all that, and whether they relate to the on or off position, each button and LED has a on_servo array and an off_servo array, and servos have on_button, off_button, on_leds and off_leds.

Each class has a static "create" method, which is used to load data from file. It may then have further static methods (identifiable by no "self" in the arguments).

It then has a constructor, "__init__", followed by other class methods.

Methods that start with an underscore are only used internally.


#### Section 9: Initialising

After classes are defined, the next section initalises some globals - most lists of things, plus the I2C bus.


#### Section 10: Saving and Loading

The next section is about saving to and loading from file. There is a "save" function that is used elsewhere, then the code to load.

Data is saved to and loaded from a single file, "servo.txt".

The file is read line-by-line, and each line interpreted based on the first letter or so - an "s", for example, indicates a servo. Buttons and LEDs are assuming to relate to the last servo listed.

Note that board addresses are in hex, other numbers are not! It does some checks on loading, but aimed at spotting bad connections, etc.
It does not check for repeated addresses or stuff like that.

After loading, it reports what it found.


#### Section 11: Command line

The next section handles command line input. It simply tries to match the input to a regular expression, and if there is a match, updates the `request` object.


#### Section 12: Main loop

Then there is the main loop. This is the heart of the code, the bit that actually reads input, moves servos and lights LEDs. The loop will run dozens of times a second. First it checks how much time has elapsed since the last loop. Then it checks button states. Next it handles requests from the command line and GUI, before finally sorting the servos.

After the loop is defined, it is set running on its own thread.


### Section 13: GUI

There are five classes associated with the GUI.

The GUI is a little complicated because we have different things access it. Usually a GUI just has to respond to the user, and update itself after that. In this case we need it to change in response to the servos and buttons. That is an issue because when we close the GUI window, they may be things still trying to access widgets in it, which can lead to exceptions getting throw or the system hanging. To avoid that we need to explicitly destroy the widgets when the window is destroyed - I think otherwise they only get destroyed if nothing has a link to them.

The other problem is that there are buttons on the GUI and buttons on the layout control panel, and much confusion between them!

The purpose of ButtonsWindow, then, is as a replacement window that will destroy the widgets the buttons are linked to.

The three XxxGridRow classes define instances of a row of widgets that relates to a servo, etc. The static methods facilitate the whole window.

The ServoWindow class is a subclass of the tkinter master window.


Finally, the last bit kick-starts the GUI (or the input loop if headless).