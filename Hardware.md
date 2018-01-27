# Hardware

There are two main components in the hardware: A Raspberry Pi 3 and an Arduino microcontroller.

## Raspberry Pi 3

The Raspberry Pi is used with a 7" touch screen to display and store the environmental conditions. It also controls the target environment of the microcontroller.

## Arduino microcontroller.

All the components are controlled from an Arduino Uno microcontroller. The system includes the following components:

* 1 [Arduino Uno](https://store.arduino.cc/usa/arduino-uno-rev3): Main microcontroller ([source code](https://github.com/PhenoTIPI/SpeedSeed3/tree/master/Software/hardware_controllers)).
* 1 [Groove Base Shield v1.3](http://wiki.seeedstudio.com/wiki/Grove_-_Base_Shield_V1.3): Allows to connect the rest of the components trough standard ports.
* 1 [Relay shield](http://wiki.seeed.cc/Relay_Shield_v3/): To turn on and off the humidity control fan and the peltier plate
* 1 [Peltier plate (TEC1-12706)](http://peltiermodules.com/peltier.datasheet/TEC1-12706.pdf) to cool the air inside the chamber.
* 1 [Artic Liquied Freezer 120](https://www.arctic.ac/uk_en/liquid-freezer-120.html) to dissipate the heat from the hot side of the peltier plate.
* 1 [Artic Freezer 11 LP](https://www.arctic.ac/uk_en/freezer-11-lp.html) to move the cool air out of the peltier plate.
* 1 [Comair-Rotron FAN 12VDC MUFFIN MC12A3](http://datasheetz.com/data/Fans/DC/CR042-datasheetz.html) to circulate the air out of the chamber when the humidity is high.
* 1 [Grove -Temperature and Humidity Sensor Pro v1.3](http://wiki.seeed.cc/Grove-Temperature_and_Humidity_Sensor_Pro/) to measure the temperature and humidity in the chamber.
* 1 [Grove - Light Sensor v1.1](http://wiki.seeed.cc/Grove-Light_Sensor/) to record the light intensity during the day.
* 1 [A-520 ATX ACE 520W power supply](http://cpc.farnell.com/ace/psuace52012cm/psu-520w-atx-12cm-fan-grey-ace/dp/CS20912) to power the fans and peltier plate. 
