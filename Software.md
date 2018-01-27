# Software

## Arduino micro-controller

The Arduino micro-controller is used to monitor the status of the chamber via several sensors and

The status of the chamber and the target parameters are stored in the ```CurrentStatus``` data structure defined in [datastructures.h](https://github.com/PhenoTIPI/SpeedSeed3/blob/master/Software/hardware_controllers/src/datastructures.h).

The controller is always in a loop comparing the expected ![](images/MainControler.png "Arduino loop")
