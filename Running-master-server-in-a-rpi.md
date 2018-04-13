1: Download the latest mono by following [this guide](http://www.mono-project.com/download/stable/#download-lin-raspbian)  
2: Create the following files in desktop:  

AutorunMSNightly.sh
```
#!/bin/bash
cd /home/pi/Desktop/MSNightly
while :
do
mono /home/pi/Desktop/MSNightly/MasterServer.exe /nightly /p:8750 /g:8751
sleep 30s
done
```

AutorunMS.sh  
```
#!/bin/bash
cd /home/pi/Desktop/MSNightly
while :
do
mono /home/pi/Desktop/MS/MasterServer.exe
sleep 30s
done
```
Give them run permissions with   
`chmod +x /home/pi/Desktop/AutorunMSNightly.sh`  
`chmod +x /home/pi/Desktop/AutorunMS.sh`

5: Download Master server and drop them in a desktop folder called MSNightly and another one called MS  
6: Add the following 2 lines into the file: `/home/pi/.config/lxsession/LXDE-pi/autostart`

You might need to run  
`sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart`  
to edit it

Add the following bold lines:

@lxpanel --profile LXDE-p  
@pcmanfm --desktop --profile LXDE  i  
**@lxterminal -e /home/pi/Desktop/AutorunMS.sh**  
**@lxterminal -e /home/pi/Desktop/AutorunMSNight.sh**  
@xscreensaver --splash  
point-rpi  

7: Now after reboot (`sudo reboot`) you can see the processes running with `screen -list` and attach to them if needed