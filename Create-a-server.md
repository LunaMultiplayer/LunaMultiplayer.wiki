### Before creating a server you must have a clear knowledge of what is a [LAN](https://www.computerhope.com/jargon/l/lan.htm), [external IP](https://www.computerhope.com/jargon/e/externip.htm), [internal IP](https://www.computerhope.com/jargon/i/internip.htm) and what opening a port does

---

# Windows prerequisite

- You need ".NET Runtime" 5 or above installed. Get the x64 version (unless you're running a 32 bit OS) [here](https://dotnet.microsoft.com/download/dotnet/5.0)   
   

![Download net runtime](../blob/master/Documentation/CreateServer/NetRuntime.png?raw=true)

---

# Linux/Raspberry Pi prerequisite

- You **need to have** basic Linux knowledge (how to run a console, apt-get, etc)  
##### LMP version >= 0.28 (KSP >= 1.12)
- You need dotnet installed. Get it [here](https://docs.microsoft.com/en-us/dotnet/core/install/linux). If you're using a Raspberry Pi, you need to download the Arm32 binaries from [here](https://dotnet.microsoft.com/download/dotnet/5.0) and follow [these](https://docs.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual) install instructions.
##### LMP versions < 0.28 (KSP < 1.12)
- You need the latest mono version. You can get it following the manual [here](https://www.mono-project.com/download/stable/#download-lin)

---

### Instructions:

1. Download the LMP [latest release](./How-to-get-the-latest-version-of-LMP) or the [nightly version](./How-to-get-nightly-builds).
2. Put the folder 'LMPServer' somewhere you like (but **not** inside the GameData folder of KSP!)
3. Start the server:
 - Windows: Start the 'Server.exe'
 - Linux/Raspberry pi LMP version >= 0.28 (KSP >= 1.12): Start the server with the command `dotnet Server.dll`  
 - Linux/Raspberry pi LMP versions < 0.28 (KSP < 1.12): Start the server with the command `mono Server.exe`  
4. Stop the server:
 - Windows: Stop the server by closing the 'Server.exe' application.
 - Linux/Raspberry pi: To stop the server, kill the process with **Ctrl + C**.
5. You can now change the server configuration (Config/*.xml files) and start again.
 - **Be sure to know how to correctly edit an XML!**  
   Example:  
   This is an empty node: `<AdminPassword />`  
   This is also an empty node `<AdminPassword></AdminPassword>`  
   To add a password you need to do `<AdminPassword>MYPASSWORD</AdminPassword>`  
6. To connect you need the LMPClient installed. Follow the installation instructions [here](./How-to-install-LMP).

- If you host the server and you want to **connect to your own machine** you should use your local IP: **127.0.0.1**
- If you are in a **LAN game**, the other clients must connect to your machine using your LAN IP (usually something like 192.168.---.---)
- The other clients can connect through the server browser (no need to open ports) or they can connect manually using your public IP address (you will need to open the UDP port that LMP uses (8800 by default))

---

### Important notes:
#### Network:
- If you use **Hamachi**, proxies, VPN or something similar, **you're on your own**. LMP **does not support them**
- Check that neither your router nor your computer block [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) packets (ping requests) as otherwise you will appear with an infinite ping (∞) in the server browser.
- Port 8800 is the default **UDP** port on LMP but it can be changed in one of the settings files.
- You **don't need to open ports** unless you want that the clients connect to your server **manually** (entering the IP) and without the use of the [master server](./Master-server).
- If you want to allow clients to connect to your server **manually**, be sure to open your **UDP** port or put your local IP address in the DMZ alternatively.
- Be sure that the port protocol is **UDP** as usually routers default to **TCP**.  
- Check that your firewall does not block the traffic on that port aswell.
- If you do bad stuff your IP might get banned so behave decently. You can check the ban list [here](../blob/master/MasterServersList/BannedIpList.txt)
- The current 0.29 nightlies have support for IPv6. With IPv6, even clients behind symmetric NAT or CGNAT can connect to your server. To make your server accept IPv6 connections, change the `ListenAddress` option in `ConnectionSettings.xml` to `[::]`.

#### Mods:
- Check [this page](./Mod-file) to see how to make mods/parts and expansions mandatory or forbidden

#### General:
- Settings are stored in the xml files located in the `Config` folder. There you can set up a password to make your server private, change the game mode (Career/Sandbox/Science), difficulty, etc
- If you set "Easy" as difficulty you won't see Kerbnet. Check [custom difficulty](./Set-custom-difficulty-server) page to see how to set a custom difficulty
- Do **not** put the LMPServer folder inside the `GameData` folder of KSP.
- Press `Control+C` when you want to close the server so a backup is made before exiting
- Backup the `Universe` folder in case you want to keep your saved game somewhere safe
- Remove the `Universe` folder to start a new game from scratch
- If you want to flag your server as dedicated and have a custom color or the rainbow effect in the browser check [this wiki page](./Dedicated-server)
- Do not put flags manually in the `Universe/Flags` folder! The server will correctly put them once a player use one in his vessel

---

### Docker:
To build and run the LunaMultiplayer Server as a container (on Linux, x86) with persistent data in /opt/LunaMultiplayer, create the directories:

```
mkdir -p /opt/LunaMultiplayer/{Config,Universe,Plugins,logs} && cd /opt/LunaMultiplayer/
```

Download the Dockerfile and build the container locally:
```
wget https://raw.githubusercontent.com/LunaMultiplayer/LunaMultiplayer/0.27.0/Dockerfile_Server
edit Dockerfile_Server (vi nano or whatever you are using) and change ARG LMP_VERSION=0.25.0 to current version

docker build --file Dockerfile_Server -t lmpsrv:latest .
```

Create the container and start it:
```
docker create \
  --name=lmpsrv\
  -e TZ=CET \
  -p 8800:8800/udp  \
  -p 8900:8900  \
  -v /opt/LunaMultiplayer/Config:/LMPServer/Config  \
  -v /opt/LunaMultiplayer/Universe:/LMPServer/Universe  \
  -v /opt/LunaMultiplayer/Plugins:/LMPServer/Plugins  \
  -v /opt/LunaMultiplayer/logs:/LMPServer/logs  \
  --restart unless-stopped lmpsrv

docker start lmpsrv
```
Now you can start and stop the server with docker start lmpsrv / docker stop lmpsrv. If your docker service is starting on boot, so is your luna server (if not manually stopped).

If you already had a server running elsewhere and want to migrate to container, just copy the Config, Universe and Plugins directories to /opt/LunaMultiplayer and start the container.

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Create-a-server?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)