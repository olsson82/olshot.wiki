Here you will find everything you need to get the code working.
# The board manager
We need to use [Barebones ATmega Chips](https://github.com/carlosefr/atmega) to upload the program. We are not going to use the bootloader on the chip.

First add the following in the settings under Additional boards manager: `https://raw.githubusercontent.com/carlosefr/atmega/master/package_carlosefr_atmega_index.json` then search for Barebones ATmega Chips and install it.

Then in tool menu you go under board and select **atmega328/328p** under barebones you find there.

Next set clock to **External 16 MHz** And processor you set **ATmega328p** select your programmer (**USBasp** if you have what i recommend) and press on Burn bootloader to clear the chip and inform about the settings.

When you upload you use **upload with programmer**

# The Library
To use the main unit you need some librarys. There are also some adjustments in some library you need to do to reduce the size.

## SDFat
Install SDFat library in Arduino library manager.

Inside SDFat library folder under src you find a file named **SdFatConfig.h** open that up and go down to row 40 and start enable the following define stuff:

`#define USE_FAT_FILE_FLAG_CONTIGUOUS 0`

`#define ENABLE_DEDICATED_SPI 0`

`#define USE_LONG_FILE_NAMES 0`

`#define SDFAT_FILE_TYPE 1`

Also on row 52 change from 1 to 0 on this: `#define ENABLE_ARDUINO_SERIAL 0`

What we did is removed a lot of unneeded stuff that take up a lot of memory!

## EasyNextion
Install EasyNextion library in Arduino library manager.
This is an small library that only use a few functions for Nextion displays.

## RF24
Install RF24 library in Arduino library manager.

# The code
Let's talk about the code. There is some stuff you need to know here!
## Config & Config file
The config is inside a struct called **config** and holds the info stored on the sd card. We are save the struct direct on a file on an SD Card. You can change the name of the file under the define **CNFFILE**

In the config struct there is set to 5 targets and 5 players. I Don't recommend to have to many, as the more you have the more memory is needed. You can add more targets in the **targID** and **recID** array. You don't need to add the targets here, you do that on the touch screen.

The player are under **char p1 - p5** and highscore use **char hp1-3, hd1-3, hq and hr**

The **int targets** is the amout of targets you are going to use in the game. If you only going to play with 3 targets, it will use the first 3 in the list of **targID and recID**

The **int maxrounds** is for quickdraw how many rounds you are going to use. **int maxrapid** is for how many hits you are going to use in Rapidfire.

The **int totalplayer** is how many players are going to play the game. The **int timed** are the time in millisecounds for Timed mode you are going to play. And the **int safetime** is the time in milliseconds for the failsafe function. This time is transmitted to the targets also.

**All settings can be adjusted on the touch screen. Under settings, they are saved to the SD card each time you hit the back button.**

## The Setup
The setup