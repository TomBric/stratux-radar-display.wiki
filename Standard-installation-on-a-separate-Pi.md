  1. Download the image under Releases/Assets to your local computer. Standard image is stratux-display-webconfig. If you are using an old Pi Zero1 you have to use to v32-stratux-display-webconfig image.
   2. Flash the image using Raspberry Pi Imager to your SD card (32 GB cards recommended). **Remark**: _Use Pi Imager version 1.9.6, since this version enables to set custom settings._ Use Pi Imager with the following settings:
         - Operating system to select: "Use Custom"

         <img src="https://github.com/user-attachments/assets/d1e2e4ed-836e-434e-a1a0-dbf7b5dd5d19" width="400" aspect-ratio="auto">

         - Settings:     
           - set a hostname (e.g. radar.local)
           - set pi as username and choose a password (e.g."raspberry" or whatever you can remember)
           - set Wifi: "stratux" and leave the password empty
           - set language options to your preferences
           - optional: activate ssh, if you want to login later
         
           <img src="https://github.com/user-attachments/assets/3a6191c7-847b-45ff-8633-28fb1d241427" width="300" aspect-ratio="auto">



   3. Insert the SD into your raspberry and let it boot. Since the display is not yet configured, there will be no reaction visible on the display.
   4. Connect to your stratux web interface with your PC, tablet or mobile by 
            - selecting wifi of your stratux (default is "stratux" with no password)
            - opening http://192.168.10.1 in your browser
   5. Select the "Logs" tab, and open the "stratux.log"  

      <img src="https://github.com/user-attachments/assets/2da1884e-6800-46f0-8677-bce797190626" width="600" aspect-ratio="auto">
     
   6. Go to the end of the stratux.log and look for "client connected 192.168.10.xx:4000 (radar)". xx is the last byte of the actual IP, probably 20 or 23 
  
        <img src="https://github.com/user-attachments/assets/e66619db-1745-4926-a399-ded91922585e" width="300" aspect-ratio="auto">
    
   7. Open http://192.168.10.xx in your browser. This is the port where to config interface is operating 10 minutes after reboot.
   8. You now can configure the display according to your needs (see screenshot below).
       - select the display that you are using
       - optionally: select the modes you would like to see on the display
       - optionally: select the additional devices or functions you would like to have


   9. Press "Save and reboot" at the bottom of the page and you are done!

The display should come up and display stratux-radar.
You can reconfigure your modes and other settings later on with the webconfiguration interface several minutes after a reboot.

![image](https://github.com/user-attachments/assets/95c115af-6c0b-4d79-8666-7b3c8e4e7bdc)
![image](https://github.com/user-attachments/assets/add13036-fcba-459d-aa54-d8b1990c4351)
