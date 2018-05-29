### Linux:

- Use environment variable LC_ALL=C in server and in client to avoid localization issues.  
More info [here](https://wiki.kerbalspaceprogram.com/wiki/Linux#Running_on_non-English_localized_systems).
- Get the latest version of mono [here](http://www.mono-project.com/download/#download-lin) as LMP uses several C#7 features.

### Raspberry pi

- Refer to specific configurations [here](./Running-a-server-in-a-rpi)

### General:

- There might be issues when playing with mods. Check [mod support](./Mod-support)

### Server:

- If you appear in the server browser with an infinite ping (∞), check that neither your router nor your computer block [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) packets (ping requests).
- Do **not** put the LMPServer folder inside the GameData folder of KSP.
- Port 8800 is the default port on LMP but it can be changed in the settings file.
- If you want that a client connects to your server manually, be sure to open your 8800 **UDP** port or put your local IP address in the DMZ alternatively.
- Be sure that the port protocol is **UDP** as usually routers default to **TCP**.  
- Check that your firewall does not block the traffic on that port aswell.  
- If you want to connect manually to your own server use the loopback IP: 127.0.0.1
Your friends should use your public IP (if you opened your ports) or the server browser to connect to your server.
- Be sure to know how to correctly edit an XML!  
   Example:  
   This is an empty node: `<AdminPassword />`  
   This is also an empty node `<AdminPassword></AdminPassword>`  
   To add a password you need to do `<AdminPassword>MYPASSWORD</AdminPassword>`  

---
## Slow connections
If you have a slow connection you might need to increase the timeout values.

### On the server:  
In the `ConnectionSettings.xml` edit the node:

```XML
<!--Connection timeout in ms. If no heartbeats are received after this interval, the client is disconnected.-->
<ConnectionMsTimeout>30000</ConnectionMsTimeout>
```

And increase it to 60000 (60 seconds) for example

You can also try to decrease the MTU size value if screenshots take too much time to be sent to clients.

### On the client:

- Open KSP.
- In the KSP menu, Go to the LMP settings.
- In the **Network configuration** menu, increase the timeout value or set it to infinite
- Consider lowering the MTU value if the screenshots take too much time to be uploaded. 

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Troubleshooting?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)