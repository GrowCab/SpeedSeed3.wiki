# Software

## Arduino micro-controller

The Arduino micro-controller is used to monitor the status of the chamber via several sensors.
The status of the chamber and the target parameters are stored in the ```CurrentStatus``` data structure defined in [datastructures.h](https://github.com/PhenoTIPI/SpeedSeed3/blob/master/Software/hardware_controllers/src/datastructures.h).

The controller is always in a loop comparing the target parameters and listening for commands from the serial port.

![Control flow](images/MainControler.png "Arduino loop")


### Read environmen
