CO (carbon monoxid) is a dangerous gas, especially in airplanes where it may enter the cockpit. I equipped the stratux display software with a sensor, which is able to detect 1 to 1000 ppm of CO. According to FAA rules a concentration of more than 50 ppm for 5 minutes should be alerted.

I used the MICS-5524 sensor to detect CO and other critical gases in the cockpit. The sensor is mounted into the 3D-printed front of the display (in this case the epaper-version). The sensor is connected to an analogue-digital converter ADS1115 and then connected to the GPIO input.
Overall the additional hardware is around 15 Euros from a cheap source.

![CO-Warner](https://github.com/TomBric/stratux-radar-display/blob/main/.github/images/CO-Warner2.jpg)

## List of materials for the CO-sensor addition:
 - ADS1115 ADC breakout board, multiple sources, e.g. [Berrybase](https://www.berrybase.de/neu/ads1115-4-kanal-16-bit-ad-wandler-breakout-board)
 - Adafruit MICS-5524 breakout board, multiple sources, e.g. from [China](https://www.ebay.de/itm/173888058158)


Connections from ADS1115 to PI zero 2:  
| Cable on ADS1115 | Connection Point on Pi |
| ------------- | ------------- |
| SDA  | PIN #3 on GPIO |
| VDD + 5V  | PIN #4 on GPIO |
| SCL| PIN #5 on GPIO |
| GND  | PIN #6 on GPIO |
| Addr  | PIN #9 (GND) on GPIO |
 
Connections from MICS-5524 breakout sensor to ADS1115:
| Cable on MICS-5524 breakout | Connection Point at ADS1115 |
| ------------- | ------------- |
| +5V | VDD on ADS1115 |
| GND  | GND on ADS1115 |
| A0 | A0 on ADS1115 |

