_This really only deals with issues I have come across, so I cannot claim it is comprehensive. It will get updated as other issues come to light._

Messages in the terminal window will inform you of any problems – though whether they are clear is debateable! If there is an issue with the configuration, the system should detect that, and report it before terminating.

### Off-line

If the software is running okay, but nothing happening on the layout, it might be in off-line mode. If that is the case, the windows will say “off-line” in the title. This is a testing mode, and the software is will not be communicating with the I2C boards. To change that, edit the config.py file. In the first line you need to replace “False” with “True” (note the capital “T”).

### Cannot communicate 1

_An issue with the data lines on the I2C bus._
The software will first check if it can communicate with the servo boards. If it cannot, it will object and give up! In that case, you will see a lot of white writing that makes little sense. However, at the top you should see a list of boards it did find, looking something like this:

```
[0x41, 0x43, 0x44, 0x70]
```

Ignore the 0x70. The other three are the servo boards it did find. If one is missing from the list, you have an issue with that board. You do not see any, it cannot find any of them. You can also use python find_i2c.py, which will continuously report the boards it can find every second.

You might want to try connecting a servo board directly to the Raspberry Pi to see if what happens.

### Cannot communicate 2

_An issue with the power lines on the I2C bus._

If the power lines have an issue, the I2C boards will seem to be connected, but when you try to change a point, you get an exception.
I do not understand why a break in the power lines causes this effect – especially given the software sets the points during start up (why is there no exception generated at that point?).

Use a multimeter to test voltages and continuity.

### Points fail to move

If the software behaves normally, but none of the points on a board are moving, it could be the servo power supply to the board (which is different to the I2B power, though they share ground). The servos have a dedicated 5V power supply that needs to be plugged in. You can check the supply at the I2C board with a multimeter (the two terminal connections at the side).

### One point fails to move

Assuming it worked previously and the data file has not been modified… Check the connections from servo to I2C board, but likely a fault with the servo, and it needs to be replaced.

