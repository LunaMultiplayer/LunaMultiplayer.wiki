### Instructions:

1. Download the latest release as described [here](./How-to-get-the-latest-version-of-LMP)
2. Put the folder 'LMPServer' somewhere you like (but **not** inside the GameData folder of KSP!)
3. Windows: Start the 'Server.exe'
3. Linux: You need the latest 'mono' version and start the server with 'mono Server.exe'  
you can get the latest version of mono [here](https://www.mono-project.com/download/stable/#download-lin)
4. Windows: Stop the server by closing the 'Server.exe' application.
4. Linux: To stop the server, kill the process with Ctrl + C
5. You can now change the server configuration (Config/Settings.xml) and start again.
6. To connect you need the LMPClient installed follow the installation instructions [here](./How-to-install-LMP)
7. If you host the server and want to connect on the same machine you should use your local IP: **127.0.0.1**
7. All other client's can connect through the master server (if enabled you can search for the name of the server) or you can connect through the public IP address of the server (you'll need to open a specific UDP port).
8. Have fun!

### Important notes:

- Do **not** put the LMPServer folder inside the GameData folder of KSP
- Port 8800 is the default port on LMP but it can be changed in the settings file.
- You don't need to open ports unless you want that the clients connect to your server manually without the use of a master server
- If you want that a client connects to your server manually, be sure to open your 8800 **UDP** port or put your local IP address in the DMZ alternatively.
- Be sure that the port protocol is **UDP** as usually routers default to **TCP**.  
- Check that your firewall does not block the traffic on that port aswell.  
- If you host locally and want to connect, you should use your localhost IP: 127.0.0.1
Your friends should use your public IP or the master server (with the server name) to connect.
- Settings are stored in the file `Config/Settings.xml`