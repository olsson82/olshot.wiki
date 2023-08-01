Here we will give you information on how to build the system and what you need.

Inside each kicad folder theres another folder (yes it's true) that is named bom. There is a html page there you can use when you soldering your pcb boards.

## Build Main Unit
In the kicad folder there a file name bomlistall.csv that have all the components that needed to the pcb. You also need an Nextion Display

![Main Unit](https://github.com/olsson82/olshot/assets/122672087/c18e5ffb-353f-4624-a137-92d6acfb7edc)


## Build Target Sensor
In the kicad folder there a file name bomlistall.csv that have all the components that needed to the pcb.

![Target Sensor](https://github.com/olsson82/olshot/blob/main/image/target/targetsensor.png)

### Do it your self
If you would like to solder everything your self you can check the schematic above. And check the bomlistall.csv for all the components.

### Use the PCB
The PCB is the recommended way of building. I have prepared this for [JLCPCB](https://jlcpcb.com) manufactoring with all smd components. If you never order from there, take a look at [this](https://www.youtube.com/watch?v=VejO8rDdhzo) youtube video on how you do it. Inside the order folder in kicad folder you find zip file with the pcb layout and also the parts list and position list for the [JLCPCB](https://jlcpcb.com) manufactoring. That partlist holds the parts number that [JLCPCB](https://jlcpcb.com) has. **If you have done changes you should not use this files. Then you need to do new ones.**