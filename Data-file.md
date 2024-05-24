The software will try to load up a data file when it starts (in addition to a [configuration file](https://github.com/ThePix/ServoMaster/wiki/Configuration-file), which allows you to set options). This must be called "servo.txt" and be in the same folder as the program.

If the file cannot be found you will see this message:

```
ERROR: Failed to open the configuration file, servo.txt.
```

The file describes the hardware. Each line defines a device (an I2C board, servo, LED, etc.), and the first few characters determine what that is. Lines containing only white space are ignored, as are lines that start with a `#`. If it cannot understand a line, the program will give a message saying why and will terminate.

It can be split into three parts (four if you have a [Trackplan](https://github.com/ThePix/ServoMaster/wiki/TrackPlan))


### I2C boards

The first part defining the I2C boards. An example:

```
S0x40
S0x41
IO0x24
LCD0x20
UPS0x42
```

These five lines set up I2C boards: two for servos on 0x40 and 0x41; an I/O board on 0x24; an LCD on 0x20; and a UPS hat on 0x42. Note that it uses hexadecimal, as this is the convention for board addresses (the "0x" indicates hexadecimal, but it will assume it is hexadecimal even if you omit the "0x").

### Servos

The second section sets up servos, with associated buttons and LEDs. This example sets up a single servo with an "on" button, an "off" button and two corresponding LEDs.

```
s 0.0, 1000, 0, 90, 170, station up bay
b on 0.1
b off 0.2
l on 0.12
l off 0.13
```

The address of each device is in the form `<board>.<pin>`. The board is as per the order entered in the first section, and starts from zero for each type, so the fist servo board is 0, and the first I/O board is also zero. In this example, the servo is on board `0`, so this is the first servo board listed, and the buttons and LEDs are all on board `0` so they are connected to the first I/O board listed. The pins are as written on the board.

The servo is set to have a speed of 1000, and to move from 0° to 170°, centred at 90°, and is called "station up bay".

Pins on the I/O board can be set to be inputs or outputs, but this is done in the software. Just make sure you do not try to set a pin to be both.

You can have any number of buttons and LEDs assigned to a servo, allowing you to have multiple control panels. It will warn you if there are no buttons or no LEDs, or if the number of "off" buttons/LEDs does not match the number of "on" ones.

You can also assign the same button/LED to multiple servos.


### Flashing LEDs

_This section is optional!_

You can also set LEDs to flash in a pattern. Use an 'f' to indicate a flasher. The next character indicates the type; simple, random or pattern. Then there is the address as usual. Times are in tenths of a second. 

```
fs 1.13, 20, 10, 30
fr 1.14, 20, 10, 30
fp 1.15, 20, *.*.*.....
```

The first line gives simple flashing for the LED on board 1, pin 13. It will wait 2 seconds, then go on for 1 second, off 3 seconds, on 1 second and so on. Although this is pretty basic, it is all you would need to set a sequence for traffic lights, for example.

The second line gives a random flashing LED. It is set up the same but the time the LED is off and on will vary between each cycle.

The third line gives a flashing pattern After a wait of 2 seconds, the sequence starts, with the sequence defined by dots and stars. Each dot represents 0.1 seconds with the LED off, whilst a start indicates 0.1 second with it on. The above sequence will have the LED flash three times then wait.