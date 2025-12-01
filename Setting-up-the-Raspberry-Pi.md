### Hardware Set-up

The Raspberry Pi (RPi) is a basic computer, and as such has most of the features of a computer. It can be connected to a monitor, mouse and keyboard, and it stores data on the equivalent of a hard-drive. The model I am using, Raspberry Pi 4B with 2 GB RAM, uses a micro-HDMI connection to a monitor.

It requires a micro SD Card, which acts as the hard-drive (the card should come with an adapter so it can be used as a normal SD card, which you will need to connect to your computer). The SD Card must have the operating system installed on it before the RPi can be used. You can download an installer [here](https://www.raspberrypi.com/software/). Once downloaded, run the software on your computer to install Raspberry Pi Imager, and allow it to start.

In the imager, select the Raspberry Pi Device, Raspberry Pi 4 in this case; the Operating System, Raspberry Pi OS (64 bit); and Storage, your SD card. Should look like this, though the Storage will vary depending on your SD card.

![image](https://github.com/ThePix/ServoMaster/assets/9852110/79917924-c47b-469a-a22b-5ff6b640b47f)

It will ask if you want to customise settings, just say "No", then it will say it will delete everything on the SD card, say "Yes". It will take a few minutes (took 12 minutes when I did it). You may get warnings about the drive being empty or needing formatting; just ignore them (or click cancel). At the end it will say the card can be removed. Do so, and put in the RPi.

You may want an uninterruptible power supply (UPS) for the Raspberry Pi. This will ensure it gets shut down properly if someone just pulls the power - which will happen on a regular basis for a model railway I assume. I use the [Waveshare USP hat](https://www.waveshare.com/wiki/UPS_HAT) and the software is written for that. This fits under the Raspberry Pi and communicates over the I2C bus. The manual for it is [here](https://www.waveshare.com/wiki/UPS_HAT_(B)). The UPS hat has an on-off switch. Once the batteries are in place, it can be turned on, and the RPi will fire up.

On first-time boot up, there is some installation to be done, but thereafter booting up takes less than a minute. 

Part of the installation is connecting to a wi-fi; you will need to  do this to get the ServoMaster software.

It may ask to check for, and install, updates. It is probably a good idea to do that, though it will take some time (say about ten minutes), and will require restarting afterwards.

The operating system is a version of Linux; it looks a bit like Windows but is not the same.

### Turn on I2C

The system uses I2C to communicate with servos, etc. and you will have to turn this on in the preferences on the Raspberry Pi. Click on the raspberry icon, top left, and select _Preferences - Raspberry Pi Configuration_, then  go to the "Interfaces" tab, and turn on I2C. It will probably want to restart after you turn it on.

### The command line.

Most of the stuff you will be doing will involve typing commands at the command line interface (CLI). To get to that, click the fourth icon along the top; a black box with >_ inside it.


### Remote connection

[Raspberry Pi connect](https://www.raspberrypi.com/documentation/services/connect.html) is optional, but a good idea. It allows you to connect to the RPi remotely, so you can configure it from a computer (without needing to connect mouse, keyboard and monitor to the RPi).

At the command line, type:

    sudo apt install rpi-connect

After the software installs, turn it on:

    rpi-connect on

You then need to sign-in to a connect account by clicking the icon top right (a circle with two squares on it). You may need to set up a new account, but it is free. You will have to give your RPi a name too. You should only need to do all that once; it should remember the settings even after restarting.

Now on your computer, open a browser and go to your [Raspberry account](https://id.raspberrypi.com/sign-in), and your RPi should be there. Click on "Connect via", and select "Screen sharing".


### Virtual Environment

A bit of background... All modern software uses libraries - code that has been written by someone else to do the basics that you can build on top of (also called packages or modules). You will need some to communicate with devices from the RPi. Different projects require different sets of packages, and there are potential conflicts between them, especially when packages in turn use other packages that mismatch the version. That is not an issue here as we have just one project, but we do need to take account of the solution Python imposes on us.

Recent versions of Python have "virtual environments" built in with the idea that you set up one environment for one project with its set of packages and another environment for your other project. And Python will not let you download packages unless you are in a virtual environment. Except when it does...

Further confusion arises from the fact that this is a recent change, so much of the documentation does not mention dealing with virtual environments because it predates the change.

If you try to install a package when not in a virtual environment, you will get this message:

```
This environment is externally managed
To install Python packages system-wide, try apt install python3-xyz, where xyz is the package you are trying to install.
```

So we need a virtual environment, in this example called "pdmrs". You can create one like this:

```
python -m venv pdmrs --system-site-packages
```

It then needs to be turned on (and you need to do this each time you open a command prompt):

```
source pdmrs/bin/activate
```

You also need to keep all your files inside the pdmrs folder.

### ServoMaster

You need to download the files from this repository into the new pdmrs folder.

Go to the code page (link towards the top of this page, left side). Click the green "Code" button, and select "Download ZIP". Go to the downloads folder, right click and do "Extract here", then go into the ServoMaster-main folder, and drag all the files into the pdms folder.



### Packages

Once you have a virtual environment created and activated, you can install the packages you need. There are two commands for downloading Python packages,, "pip" and "apt-get"; "pip" seems to be the preferred.

Sometimes "pip" is called "pip3". You will have to see which is right for you. I set up two identical devices about six months apart; the first uses "pip" the second "pip3". Who knows why?

You will often see the command preceded by "sudo".  This stands for "super user do" and allows you to run a command as the administrator. That should not be necessary when using pip in a virtual environment.

I am using a set of packages known collectively as CircuitPython. CircuitPython is designed for microprocessors, rather than RPi, and so we use Adafruit Blinka to emulate a microprocessor. Pillow, by the way, is used for graphics. Hopefully this is transparent to the user - I only mention it to give context to the names.

```
pip install adafruit-circuitpython-pca9685
pip install adafruit-circuitpython-servokit
pip install adafruit-circuitpython-charlcd
pip install adafruit-circuitpython-pcf8575
pip install adafruit-circuitpython-ina219
pip install Pillow
```

Note that you can do `pip list` to check what is installed. There will be several besides the above.

There is an introduction to CircuitPython [here](https://learn.adafruit.com/circuitpython-essentials/circuitpython-i2c). The first program is worth running as it reports I2C devices on the bus, confirming there is a connection, and the basics are working.

You also need to get the library for the UPS hat, if yoiu are using it. This is not available with PIP (as far as I know), instead you need to download the compressed file from [here](https://files.waveshare.com/upload/d/d9/UPS_HAT.7z). It will then need to be unpacked; as before go to the downloads folder, right click and do "Extract here", then go into the UPS_HAT folder, and drag INA219.py into the pdms folder. You need to end up with the file INA219.py in the same directory as servo.py, config.py and servo.txt.

To run the program, go [here](https://github.com/ThePix/ServoMaster/wiki/Running-ServoMaster).

---

If you get an error saying `cannot import name 'imagetk' from 'pil' try this:

```
sudo apt-get install python3-pil.imagetk
```