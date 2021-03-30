DHT11 sensor gives humidity and temperature data. The pin interface looks like:

### _**DHT11 Image:**_
![](https://github.com/SatyadevGolla/IOT/blob/main/Images/DHT_11.jpg)

There are two different versions of the DHT11 sensors. One type has four pins, and the other type has three pins. The DHT11 we have used is a 4-pin sensor, these pins are VCC, DATA, GND and one pin is not in use (NC - Not Connected) shown in fig above.

### _**Example Interface/Circuit:**_
![](https://github.com/SatyadevGolla/IOT/blob/main/Images/Interface.png)

**Wiring the DHT11 to Node MCU:**

### Before wiring:

![](https://github.com/SatyadevGolla/IOT/blob/main/Images/Wiring_before.png)

1. VCC : Voltage Common Collector
**Pin 1** of the DHT11 goes into +3v of the NodeMCU.

2. Data Out to Digital Pin D33:
**Pin 2** of the DHT11 goes into Digital Pin D33 of the NodeMCU. //

3. Ground - Pin 3 of the DHT11 goes into the Ground Pin (GND) of the NodeMCU. (Black wire).
**Pin 3** of the DHT11 goes into Ground Pin (GND) of the NodeMCU.

### After wiring:

![](https://github.com/SatyadevGolla/IOT/blob/main/Images/After_Wiring.jpg)

Once we wire the above mentioned, we can then connect the USB port of NodeMCU to Laptop.

Also, before we use the DHT11 with NodeMCU, we need to install the DHTLib library. It has all the functions needed to get the humidity and temperature readings from the sensor.

### **Snippets from the code:**
1. We use the DHT library in the code by writing the following line:
#include<DHT.h>

2. We also need to define the type of DHT Sensor. Since we're using a DHT11 sensor, we can write like this.
#define DHTPIN 33 // Digital pin connected to the DHT sensor. 33 is the pin used.

3. Then define the DHT parameter to Initialize DHT sensor.
DHT dht(DHT_PIN, DHT_TYPE);

4. Inside the void setup function, It is written to initialize the Serial Communication and the DHT Sensor.

5. A function named 'loop' to return humidity and temperature recursively.