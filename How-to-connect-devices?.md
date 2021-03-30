DHT11 sensor gives humidity and temperature data. The pin interface looks like:

// DHT11 Image //


Wiring the DHT11 to Node MCU:

VCC : Voltage Common Collector

Pin 1 of the DHT11 goes into +3v of the NodeMCU.

Data Out to Digital Pin D33:

Pin 2 of the DHT11 goes into Digital Pin D33 of the NodeMCU. //

Ground - Pin 3 of the DHT11 goes into the Ground Pin (GND) of the NodeMCU. (Black wire).

Pin 3 of the DHT11 goes into Ground Pin (GND) of the NodeMCU.

Also, before we use the DHT11 with NodeMCU, we need to install the DHTLib library. It has all the functions needed to get the humidity and temperature readings from the sensor.

We use the DHT library in the code by writing the following line:
#include<DHT.h>

Then define the digital pin in which the DHT11 is connected to.

#define DHTPIN 33     // Digital pin connected to the DHT sensor


Once we wire the above mentioned, we can then connect the USB port of NodeMCU to Laptop.
