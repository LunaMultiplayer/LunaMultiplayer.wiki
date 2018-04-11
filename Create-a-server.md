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