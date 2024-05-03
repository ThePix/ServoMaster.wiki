TrackPlan gives you a way to see the state of points and to change it visually. I was not intending to include this originally, so it is kind of bolted on, but looks to be an alternative way to control your points if you have a monitor and mouse.

It does require some setting up in the servo.txt file, so this page is main concerned with that.

Here is the trackplan we are heading to. Points have green lines to indicate the route set, and pale grey the other way. A user can left click a point to set it to straight or right click to set it to branch.

![trackplan](https://github.com/ThePix/ServoMaster/assets/9852110/d9eea20d-148d-40fd-ad63-d2daaf54c528)

### Servos and Points

Each servo therefore needs some extra data to position it on the screen. This is the data for the left most point.

```
s 0.0, 1000, 0, 90, 170, [A 1, 3] one
```

The new data is in square brackets, and consists of one or two letters, then two number, separated by a comma. The numbers are the x- and y-coordinates. Note that the grid is stretched out width wise, and that y is zero at the bottom.

The letters define the point. An "A" indicates the branch is above the straight, while "B" indicates it is below. You can also use "Y" for a Y-point. In addition you can put a "r" before the letter to have it reversed.

Here is the second point, the other half of the cross-over. The point is reversed, and the branch s below. It is one unit to the right, so x is one more, but two units higher, so y is now 5.

```
s 0.1, 3000, 10, 110, 120, [rB 2, 5] servo 2
```

### Connectors

Connectors are blue lines representing other sections of track. In servo.txt there are denoted by "-c" at the start of the line, followed by a character, then two numbers separate by a comma. As before, the numbers are the x- and y-coordinates.

The character can be a hyphen, indicating a horizontal line, u or U to indicate a line going up, or d or D to indicate a line going down. A capital will give a steeper slope.

```
-c - 1, 5 
-c - 2, 3 
-c - 3, 5 
-c - 3, 3 
-c u 5, 6 
-c - 5, 5 
-c - 5, 3 
-c d 5, 2 
```

### Platforms

A thick grey line gives a platform. In servo.txt, this is denoted by "-p", followed by the usual two numbers.

```
-p 7, 6 
```

### Text

Use "-t" to denote text, together with the position, followed by the text. The text will be more-or-less centred on the given position, though the y-position is a bit suspect.

```
-t 3, 8 The Station
```


## Notes

At this stage this is a bit experimental and rough around the edges. A way to centre it and to change the window size would be useful!

There are some settings you can adjust in servo.py. Settings are done via constants in Python code. There are all set at the top of the file.  The settings for the image above are:

```
SHOW_TRACKPLAN = True
SHOW_GRID = False
WIDTH = 800
HEIGHT = 200
X_SCALE = 50
Y_SCALE = 10
X_OFFSET = 0
Y_OFFSET = 0
X_MIRROR = False
Y_MIRROR = False
```

Setting SHOW_GRID to True will display dots to show a grid, which may be helpful when creating the track plan. WIDTH and HEIGHT are obvious. X_SCALE and Y_SCALE determine the number of pixels in each direction for one unit of the grid. Note that it looks best if X_SCALE is a good fives time Y_SCALE. Use X_OFFSET and Y_OFFSET to position the trackplan within the window. You can also mirror the plan left to right and top to bottom, and setting both to true is like rotating it 180°.
