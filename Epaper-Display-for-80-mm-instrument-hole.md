This is an inspriation how you can build an Epaper-Display for your 80 mm instrument hole (3 1/8 inches). It connects to a separate Stratux. You can also install multiple of these displays in your airplane.


## List of materials
- Rasperry Pi Zero 2 W, many suppliers, e.g. [welectron](https://www.welectron.com/Raspberry-Pi-Zero-2-W)
- 3.7 inch Epaper display 18381, [waveshare](https://www.waveshare.com/product/displays/e-paper/epaper-2/3.7inch-e-paper.htm), e.g. supplied by [welectron](https://www.welectron.com/Waveshare-18381-37inch-e-Paper)
- Epaper Driver Hat 13512 (universal) [waveshare](https://www.waveshare.com/e-Paper-Driver-HAT.htm), e.g. supplied by [welectron](https://www.welectron.com/Waveshare-13512-e-Paper-Driver-HAT)
- SD card extender to be able to access the SD from the front, e.g. supplied by [reichelt](https://www.reichelt.de/de/de/raspberry-pi-microsd-verlaengerung-flexibel-15cm-rpi-msd-fl15-p223611.html?PROVID=2788&gclid=EAIaIQobChMIrLqtu_m69AIVV5BoCR174QwlEAQYBCABEgKnVvD_BwE&&r=1)
- 32 GB SD card (at least 16 GB should be used), my suggestion is San Disk Ultra 32 GB
- Step-Down power converter to connect to 12 or 24 v:    LM2596   (lots of suppliers), [ebay](https://www.ebay.de/sch/i.html?_from=R40&_trksid=p2380057.m570.l1313&_nkw=LM2596&_sacat=0)
- 3 x micro switches 6x6 mm, length 17mm or 20mm (lots of suppliers, [reichelt](https://www.reichelt.de/kurzhubtaster-6x6mm-hoehe-9-5mm-12v-vertikal-taster-3301b-p27893.html?PROVID=2788&gclid=EAIaIQobChMI_JTptfu69AIVRI9oCR2PggmmEAQYAiABEgICS_D_BwE) or ebay)
- distance holder (brass) and screws 2.5mm, lots of suppliers, e.g. [amazon](https://www.amazon.de/beihuazi%C2%AE-Abstandshalter-Distanzh%C3%BClsen-Abstandsbolzen-Raspberry/dp/B08M3BVC9Q/ref=asc_df_B08M3BVC9Q/?tag=googshopde-21&linkCode=df0&hvadid=474108571147&hvpos=&hvnetw=g&hvrand=16640392095588071284&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044600&hvtargid=pla-1026068510543&psc=1&th=1&psc=1)
- small black M2 screws for fixing the epaper-hat and the micro switches, e.g. [amazon](https://www.amazon.de/gp/product/B07RYLM9N2/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
You can either use Aluminum (0.5 mm sheets) for building the case or use the provided 3D print files to fully 3D print your instrument.
- D-SUB 9 pole male and female connector for power supply at the back, e.g. [reichelt](https://www.reichelt.de/de/de/d-sub-buchse-9-polig-loetkelch-d-sub-bu-09-p6948.html?r=1), [reichelt](https://www.reichelt.de/d-sub-stecker-9-polig-loetkelch-d-sub-st-09-p6985.html), [reichelt](https://www.reichelt.de/d-sub-kappe-f-9-polig-d-sub-schwarz-gerade-kappe-kg-09-p114016.html), [reichelt](https://www.reichelt.de/d-sub-schraubsverriegelungssatz-bkl-10120291-p235632.html?search=D-SUB+schraube)
- for Intercom sound: [USB-Sound adapter](https://www.raspberrypi-spy.co.uk/2019/06/using-a-usb-audio-device-with-the-raspberry-pi/)


## 3D print files
- OpenScad (if you want to modify something) [source](https://github.com/TomBric/stratux-radar-display/blob/main/.github/3D%20Files/80-mm-Epaper-Display-only.scad). Modifying the value of "display_offset = 0;" from -8 to +8 allows you to move the front to the left or to the right
- STL-File (for direct printing) [source](https://github.com/TomBric/stratux-radar-display/blob/main/.github/3D%20Files/80-mm-Epaper-Display-only.stl)

## Hints for building
- First 3D print the front, consisting of 3 parts: front, cover and latch for the micro switches. 
- Mount the Epaper-adapter into the space inside the front (use 2 mm screws for that)
- Connect the epaper display (be careful). If you want, you can just clue it on the front.
- Put the cover on top of the epaper and front and push slightly. The epaper display should now be held exactly in the front/cover.
- Install and solder cable to 3 micro-switches (17 mm or 20 mm long switches). Install the micro-switches in the front, using M2 screws and using the printed back-latch
- Install the sd card extender in the front and fix it from the back with hot-glue
- connect all cables and test the functionality of the display

- Cut the aluminum case or print the case in 3D

- Install the Epaper-hat on the right side of the case with 5 mm brass holders. 
- On top of the Epaper-hat install the Pi Zero 2 with brass holders

- Install the LM2596S step down converter on the left side of the case, again using brass holders


- Power connections to a Pi Zero: Since the zero has no voltage protection, you can directly solder the power cables into the GPIO holes:
    | Cable  | Connection Point on Pi Zero or Zero2 |
    | ------------- | ------------- |
    | VCC + 5V  | PIN #2 or Pin #4 at GPIO |
    | GND | PIN #6 at GPIO  |

- If you additional want a line based sound output to your intercom, connect the usb sound card to the Pi Zero:
    | Cable  | Connection Point on Pi Zero or Zero2 |
    | ------------- | ------------- |
    | VCC + 5V  | PP1 |
    | GND | PP6  |
    | Data+| PP22  |
    | Data-| PP23  |

  see this illustration -> scroll down [here](https://www.raspberrypi-spy.co.uk/2019/06/using-a-usb-audio-device-with-the-raspberry-pi/)


Cooling should not be a problem, the case is large enough and has opening holes. No fan is required for the Pi Zero/ Pi Zero 2.

As a final step install the provided stratux-radar-display image with Raspberry Pi Imager on an at least 16 GB sd card.
