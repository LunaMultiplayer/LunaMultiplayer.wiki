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

Those files will restart MasterServer even if there's an error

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

7: Now after reboot (`sudo reboot`) process will start

---

### If you need to setup a VNC:

1: Download X11VNC: `sudo apt-get install x11vnc`  
2: Edit the file /boot/config.txt with: `sudo nano /boot/config.txt`  
3: Write the following at the bottom. This will make VNC work in a good resolution.  

```
hdmi_force_hotplug=1
hdmi_ignore_edid=0xa5000080 	 
hdmi_group=2	 
hdmi_mode=34
```
Other video modes can be found [here](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md)

4: Write the bold line into the autostart file:  

@lxpanel --profile LXDE-pi  
@pcmanfm --desktop --profile LXDE-pi  
**@x11vnc -forever -display :0 -ultrafilexfer -nopw**  
lxterminal -e /home/pi/Desktop/AutorunMS.sh  
lxterminal -e /home/pi/Desktop/AutorunMSNightly.sh  
@xscreensaver -no-splash  
@point-rpi  

#### WARNING: If you want to use VNC with a password add the parameter `-usepw` and remove the parameter `-nopw`