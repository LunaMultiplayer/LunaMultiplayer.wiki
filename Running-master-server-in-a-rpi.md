1: Download the latest mono by following [this guide](http://www.mono-project.com/download/stable/#download-lin-raspbian)  
2: Get "screen" `sudo apt-get install screen`  
3: Create the following commands in the `etc/rc.local` file  
You might need to edit in nano and with sudo. That would be: `sudo nano /etc/rc.local` 

```
sudo su pi -c "/usr/bin/screen -dmS MasterServer /home/pi/Desktop/AutorunMSNightly.sh" &
sudo su pi -c "/usr/bin/screen -dmS MasterServerNightly /home/pi/Desktop/AutorunMS.sh" &

exit 0
```
Then press Control+X to exit and Enter twice  
4: Create the following files in desktop:  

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
6: Now after reboot (`sudo reboot`) you can see the processes running with `screen -list` and attach to them if needed