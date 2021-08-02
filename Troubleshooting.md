### Can't connect to my friend server / A friend cannot connect to my server
- If you use **Hamachi**, proxies, VPN or something similar, **you're on your own**. LMP **does not support them**
- Read **completely** the [create a server](./Create-a-server) page
- If server list connection does not work try direct connection by opening your port.
- Try to connect to a public server to see if it's a problem of the host or the client
- Network problems are difficult to solve ant there are no generic solutions

### I can see me friend but he can't see me / I can't see other players

- This usually happens when you use a part that the other players don't have. Probably you are using a part from a DLC or a mod that your friend doesn't have.

### There's lagging
- **If your KSP clock is yellow** it means that your KSP is struggling to keep the physics clock at 30fps. This usually happens when the vessel has too many parts and as LMP doesn't have server side physics the KSP clock will have to sync with the server clock once the difference is big. During that synchronization the throttle is reset and the vessel "jumps". Try to use vessels with less parts or reduce the amount of visual mods so the KSP clock is not yellow

---

### Versioning:

- LMP will only be compatible with the latest KSP version. We **don't support** older KSP versions as this is very time consuming and we have limited resources. If you want LMP to work in an older KSP version, feel free to download the code and compile it for your needs

---

### Limitations:

- LMP experience is a bit different from the standard KSP experience. Be sure to check the [limitations](./Limitations) page to see what behaviours are different

---

### Linux:

- Use environment variable LC_ALL=C in server and in client to avoid localization issues.  
More info [here](https://wiki.kerbalspaceprogram.com/wiki/Linux#Running_on_non-English_localized_systems).
- Get the latest version of mono [here](http://www.mono-project.com/download/#download-lin) as LMP uses several C#7 features.

### General:

- There might be issues when playing with mods. Check [mod support](./Mod-support)
- Be sure to use the **latest** version of KSP. We **do not support** old KSP versions

### Server:

- Console window closes instantly, server doesn't start: Make sure you have .NET 5 installed. [Details](https://github.com/LunaMultiplayer/LunaMultiplayer/wiki/Create-a-server)
- Read the **important notes** section in the [create a server](./Create-a-server) page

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

You can try to decrease the MTU size value if screenshots take too much time to be sent to clients.

### On the client:

- Open KSP.
- In the KSP menu, Go to the LMP settings.
- In the **Network configuration** menu, increase the timeout value or set it to infinite.
- Consider lowering the MTU value if the screenshots take too much time to be uploaded. 

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Troubleshooting?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)