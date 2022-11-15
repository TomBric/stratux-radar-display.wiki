VL53L1X is tme-of-flight distance sensor which can measure distances up to 4 meters. Using this sensor with stratux enables the instrument to detect, whether the plane is still on the ground or not. This can then be used to calculate take-off or landing distances as well as the required distance for 50 ft obstacles. Of course the measurements are only accurate with a good GPS or barometric source, but this is typically available in stratux.

The sensor needs to be installed with direct visibility towards ground. Best position is near the main gear or at the bottom of the fuselage. 
The sensor is then connected via 4 connecting cables to the stratux or stratux display (I2C).

When stratux is powered up the ground distance is measured. The display assumes airborne when this distance is more the 20 cm higher.
This are the current technical settings (can be changed in grounddistance.py):
* airborne: distance > initial distance + 20 cm
* landed after flight:  distance < initial distance + 7,5 cm
* distance measurements per second:  50 times
* speed before start or after landing, when calculation of landing distance is done:  3 kts   

# Installation example
In my taildragger installation of the sensor is in the crossing of the gear legs (bungees).

# Sensor case
Here you can find an STL file to print a case for the sensor. I used a small part of polycarbonat/Makrolon sheet (0.8 mm thick) for the window inside the case. You can just glue this small part into the case.

# Sensor connections to Raspberry:  
| Connection point at VL531L1X sensor | Pin number on Pi |
| ------------- | ------------- |
| VCC + 3.3V  | GPIO #1 3.3V|
| GND | GPIO #6 GND |
| SCL | GPIO #2 SCL | 
| SDA | GPIO #3 SDA |
 

