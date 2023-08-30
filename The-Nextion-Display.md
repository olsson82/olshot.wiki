The nextion display design is a work in progress. During the beta is not a fancy design.

You can change the design if you like using the HMI file, in Nextion Editor that you can download [here](https://nextion.tech/nextion-editor/)

If you just want to start right away, load the tft file on a fat32 formatted SD card (needs to be formatted in windows) and insert it in the nextion display sd card holder and power it up to upload the design. When it's done remove the sd card, and the nextion display is ready to use.

If you do your own design, keep in mind that there are codes in my nextion design that you need to include, check every button for that. Also the name on the page, and text that arduino needs to use need to match the code.

**The Set Time has not any function yet, as the clock function is not built in yet.**

The targets battery will be updated when the data is sent back to the main unit. It's part of the arduino code.

Good luck!