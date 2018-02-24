### LINUX:

- Use environment variable LC_ALL=C in server and in client to avoid localization issues.  
More info [here](https://wiki.kerbalspaceprogram.com/wiki/Linux#Running_on_non-English_localized_systems).
- Get the latest version of mono [here](http://www.mono-project.com/download/#download-lin) as LMP uses several C#7 features.

### General:

- Currently we only support sandbox mode.
- Mod control has not been tested and there might be issues when playing with mods.
- Still there's not an api support for other mods.
- Interpolation is half supported but still not finished.

### Server:

- Port 8800 is the default port on LMP but it can be changed in the settings file.
- If you want that a client connects to your server manually, be sure to open your 8800 **UDP** port or put your local IP address in the DMZ alternatively.
- Be sure that the port protocol is **UDP** as usually routers default to **TCP**.  
- Check that your firewall does not block the traffic on that port aswell.  
- If you want to connect manually to your own server use the loopback IP: 127.0.0.1