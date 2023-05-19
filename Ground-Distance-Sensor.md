**Remark:   Real life testing results showed that this laser based sensor is not working properly under real flight conditions at the airplane. When there is strong sunlight (which is often the case flying VFR ...) the measurements are oscillating, thus resulting in wrong measurements. I am working on testing other sensors based on ultrasonic technology. I will update software and readme accordingly as soon as a first version is working.**


VL53L1X is tme-of-flight distance sensor which can measure distances up to 4 meters. Using this sensor with stratux enables the instrument to detect, whether the plane is still on the ground or not. This can then be used to calculate take-off or landing distances as well as the required distance for 50 ft obstacles. Of course the measurements are only accurate with a good GPS or barometric source, but this is typically available in stratux.

The sensor needs to be installed with direct visibility towards ground. Best position is near the main gear or at the bottom of the fuselage. 
The sensor is then connected via 4 small cables to the stratux or stratux display (I2C).

When stratux is powered up the ground distance is measured. The display assumes airborne when this distance is more than 20 cm higher.
These are the current technical settings (can be changed in grounddistance.py):
* airborne: distance > initial distance + 60 cm
* landed after flight:  distance < initial distance + 15 cm
* distance measurements per second:  50 times
* speed before start or after landing, when calculation of landing distance is done:  3 kts   

After a stop is detected (less than 3 kts) the statistics are appended to /home/pi/stratux-radar-display/main/stratux-radar.stats. You can evaluate this file manually for all flights later on. But of course you can also see them while the display is still powered on the display under "Stats" (pressing left button when being in distance-mode). 

Remark: If you do a touch-and-go and your speed will not be less than 3 kts, this landing will not be calculated and saved. So for a proper landing calculation you have to reach less than 3 kts on the runway. If you do a touch and go, the start will be safed as well as the last landing.

# Installation example
In my taildragger installation of the sensor is in the crossing of the gear legs (bungees).
|  |  |
| --- | --- |
| ![GroundSensor](https://github.com/TomBric/stratux-radar-display/blob/main/.github/images/Sensor2.jpg) | ![GroundSensor](https://github.com/TomBric/stratux-radar-display/blob/main/.github/images/Sensor1.jpg) |

# Sensor case
Below you can find all files to 3D-print a case for the sensor. I used "CJMCU-531 Vl53l1X sensor" available from different sources, e.g.   
[Ebay](https://www.ebay.de/itm/274416718958):
* [STL for 3D print](https://github.com/TomBric/stratux-radar-display/blob/main/.github/3D%20Files/GroundSensorCase_Flat_v01.stl)
* [OpenScad Source if you need to modify](https://github.com/TomBric/stratux-radar-display/blob/main/.github/3D%20Files/GroundSensorCase_Flat_v01.scad)

I used a small part of polycarbonat/Makrolon sheet (0.8 mm thick) for the window inside the case. You can just glue this small part into the case.

# Sensor connections to Raspberry:
| Connection point at VL531L1X sensor board | Pin number on Pi |
|-------------------------------------------|------------------|
| VCC + 3.3V                                | GPIO #1 3.3V     |
| GND                                       | GPIO #6 GND      |
| SCL                                       | GPIO #2 SCL      | 
| SDA                                       | GPIO #3 SDA      |
 

