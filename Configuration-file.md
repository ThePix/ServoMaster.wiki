The software will try to load up a configuration file when it starts. This must be called "servo.txt" and be in the same folder as the program.

The file describes the hardware. Each line defines a device (an I2C board, servo, LED, etc.), and the first few characters determine what that is. Lines containing only white space are ignored.

It can be split into two parts, the first part defining the I2C boards. An example:

```
S0x40
S0x41
IO0x24
LCD0x20
```

These four lines set up I2C boards; two for servos on 0x40 and 0x41, an I/O board on 0x24 and an LCD on 0x20. Note that it uses hexadecimal, as this is the convention for board addresses.

The second section sets up servo, with associated buttons and LEDs. This example sets up a single servo with an "on" button, an "off" button and two corresponding LEDs.

```
s 0.0, 1000, 0, 170, one
b on 0.1
b off 0.2
l on 0.12
l off 0.13
```

The address of each device is in the form `<board>.<pin>`. The board is as per the order entered in the first section. The servo is on board `0`, so this is the first servo board listed. The buttons and LEDs are all on board `0` so they are connected to the first I/O board listed. The pins are as written on the board.

The servo is set to have a speed of 1000, and to move from 0° to 170°

The next five lines set up a servo; it is on the first board, and the first pin (both count from zero!). It has a speed of 1000, and moves from 0 to 170 degrees. It is called "station west".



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