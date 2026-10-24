1. For preparing an Micro SD for your pi, download raspberry pi imager from raspberry.com ([download link](https://www.raspberrypi.com/software/)). Make sure to have Pi Imager version 2.0 or newer.
2. Configure Pi imager by specifying "App Options" and then "Custom URL".  

    <img width="400" aspect-ratio="auto" alt="App options - Image Repository -  custom url" src="https://github.com/user-attachments/assets/7cea159a-69f0-458c-8848-af3085c8da12">

    Use the following URL (make sure you add no additional characters by copy and paste) and push "APPLY & RESTART"
    ```
    https://raw.githubusercontent.com/TomBric/stratux-radar-display/main/pi-imager/repo.json
    ```
3. Now select the pi hardware you want to flash. Pi Imager will give present the applicable images. 
   Continue and then use the following settings  
           - set a hostname e.g. "radar" and set an applicable localisation  
           - set pi as username and choose a password (e.g."raspberry" or whatever you can remember). Keeping pi as user is required!  
           - customize Wifi: select "OPEN NETWORK", enter "Stratux" if you use a stratux version 2.0 or newer, for older versions use "stratux"
           - optional: enable ssh, if you want to login later  
   You can also configure a secure network. In this case make sure you configure this as well in your stratux settings.

   Write the image to the card.
        
4. Insert the SD into your raspberry and let it boot. Since the display is not yet configured, there will be no reaction visible on the display.
5. Connect to your stratux web interface with your PC, tablet or mobile by 
            - selecting wifi of your stratux (default is "stratux" with no password)
            - opening http://192.168.10.1 in your browser
6. Select the "Logs" tab, and open the "stratux.log"  

      <img src="https://github.com/user-attachments/assets/2da1884e-6800-46f0-8677-bce797190626" width="600" aspect-ratio="auto">
     
7. Go to the end of the stratux.log and look for "client connected 192.168.10.xx:4000 (radar)". xx is the last byte of the actual IP, probably 20 or 23 
  
        <img src="https://github.com/user-attachments/assets/e66619db-1745-4926-a399-ded91922585e" width="300" aspect-ratio="auto">
    
8. Open http://192.168.10.xx in your browser. This is the port where the config interface is operating 10 minutes after reboot.
9. You now can configure the display according to your needs (see screenshot below).
       - select the display that you are using
       - optionally: select the modes you would like to see on the display
       - optionally: select the additional devices or functions you would like to have


10. Press "Save and reboot" at the bottom of the page and you are done!

The display should come up and display stratux-radar.
You can reconfigure your modes and other settings later on with the webconfiguration interface several minutes after a reboot.

![image](https://github.com/user-attachments/assets/95c115af-6c0b-4d79-8666-7b3c8e4e7bdc)
![image](https://github.com/user-attachments/assets/add13036-fcba-459d-aa54-d8b1990c4351)
