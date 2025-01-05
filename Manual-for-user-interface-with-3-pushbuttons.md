# Manual of stratux-radar-display (user interface with 3 pushbuttons) 
### In all screen modes:
   - middle button (>1 sec): switch to next mode (radar -> timer -> ahrs -> gmeter -> compass -> vertical speed -> display status -> stratux statux -> flight logs -> radar)
   - left button (>1 sec): start shutdown, press any other button to cancel shutdown
   - after shutdown, display can be reactivated by switching on/off
   - Epaper display: right button > 1 sec does a refresh of the display. Sometimes you may have some fragments on the display (because we are using partial refresh). Pressing the right button does a full refresh.
   
### Radar screen mode:
   - left button short: change radar range (2nm -> 5nm -> 10nm -> 40nm)
   - middle button short: enable/disable sound (if bluetooth speaker/headset is connected)
   - right button short: change height difference for traffic (1000ft -> 2000 ft -> 5000 ft -> 10k ft -> 50k ft)
   - right button long: screen refresh. This is relevant for Epaper only since it becomes "dirty" over time with partial refresh.
     
![Radar](https://github.com/TomBric/stratux-radar-display/blob/main/no-code/images/Epaper-Radar-Mode.jpg)

Recommended setting for normal piston aircraft is 5 nm and 2000 ft.

### Timer screen mode:
   - right button short:  start or stop timer (displayed in the middle)
   - left button short: start lap-timer (displayed on bottom)
   - middle short: change to countdown-setting. Here a countdown timer can be set. If the countdown runs down to 0:00, this will also be signalled by sound output in your headset
   - press middle short again to end countdown-setting. Countdown will be started, wenn timer is started. It timer is already running, countdown will start as soon as you leave the countdown setting mode

   - in countdown-setting mode:
      - press middle short again to end countdown-setting. Countdown will be started, wenn timer is started. It timer is already running, countdown will start as soon as you leave the countdown setting mode
      - press left button to increase countdown time by 10 mins
      - press right button to increase countdown time by 1 mins
      - max countdown time is 2 hours. If you set countdown time > 2 h, countdone timer will be cleared

    
![Timer](https://github.com/TomBric/stratux-radar-display/blob/main/no-code/images/Epaper-TimerMode.jpg)

 ### AHRS mode:
 - no special interaction, press middle for next mode

![AHRS](https://github.com/TomBric/stratux-radar-display/blob/main/no-code/images/Epaper-AHRS-Mode.jpg)

### G-Meter mode:
    - press short right to reset min and max values
    - press middle for next mode

![Gmeter](https://github.com/TomBric/stratux-radar-display/blob/main/no-code/images/Epaper-G-Meter-Mode.jpg)

### Compass mode:
    - press middle for next mode

![Compass](https://github.com/TomBric/stratux-radar-display/blob/main/no-code/images/Epaper-CompassMode.jpg)

### Vertical speeed indicator mode:
    - press middle for next mode
    - on epaper: press right to reset max and min values
    
### Display status mode:
    - press middle for next mode
    - press right to start bluetooth-scan
    - press left to show or modify network and other settings, press left again to select Options (external volume, registration, speak distance), press right to modify Network settings (Wifi, passphrase, stratux IP)
    
### Stratux status mode:
    - press middle for next mode
    
### Flight log mode:
    - press middle for next mode
    