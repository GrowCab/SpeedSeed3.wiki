# Arduino micro-controller

The Arduino micro-controller is used to monitor the status of the chamber via several sensors.
The status of the chamber and the target parameters are stored in the ```CurrentStatus``` data structure defined in [datastructures.h](https://github.com/PhenoTIPI/SpeedSeed3/blob/master/Software/hardware_controllers/src/datastructures.h).

The controller is always in a loop comparing the target parameters and listening for commands from the serial port.

![Control flow](images/MainControler.png "Arduino loop")


## Read environment

On each iteration of the ```loop()``` function the state of the chamber is read as described bellow.

### Temperature and humidity

The [Grove Temperature and Humidity Sensor Pro v1.3](http://wiki.seeed.cc/Grove-Temperature_and_Humidity_Sensor_Pro/) comes with a [library](https://github.com/adafruit/DHT-sensor-library) that converts the readings from the sensor to ```float``` values that are stored.  

#### dht_control.ino

```c
#include "DHT.h"
#define DHTTYPE DHT22
DHT dht(PIN_TMP_SENSOR, DHTTYPE);

void dht_setup(){
    dht.begin();
}

float dht_humidity(){
  return dht.readHumidity();
}


float dht_temperature(){
  return dht.readTemperature();
}
```
#### satus_structure.ino
```c
void status_read_environment(struct CurrentStatus * cs){
  cs->humidity = dht_humidity();
  cs->temperature = dht_temperature();
}
```

### Ligth sensor

**TODO:**  Document how to use the [Grove - Light Sensor v1.1](http://wiki.seeed.cc/Grove-Light_Sensor/)
