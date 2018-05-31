#### This document only applies for server that have "Subspace" as a warp mode

Whenever there is a player in the future and some other players in the past one problem arises.

Someone should store the actions that the player in the future is doing and the players in the past should apply them once their time is the same as when that action was taken.

When I mean "someone" it means that either the server should store those updates and serve them to the clients once they are at the same time, or the clients should store them.

- On [DMP](https://github.com/godarklight/DarkMultiPlayer), those updates are stored on every client computer.
- On LMP, those updates are stored in the server.

Storing messages at the server pros:
- Clients won't use RAM memory on their computers, that's important in the case that they are playing with resource-hungry mods

Storing messages at the server cons:
- Your server machine will need more RAM memory in case there are players playing for a long time on very distant subspaces

---

In case you want to avoid using your RAM, you can use HD space instead. LMP will create a database file and store the data there. This is specially useful in small computers like the Raspberry pi.  

To do so, edit the file `Config/RelaySettings.xml` and replace this:

```XML
  <!--Relay system mode. Dictionary uses more RAM but it's faster. Database use disk space instead but it's slower. Values: Dictionary, Database-->
  <RelaySystemMode>Dictionary</RelaySystemMode>
``` 
for

```XML
  <!--Relay system mode. Dictionary uses more RAM but it's faster. Database use disk space instead but it's slower. Values: Dictionary, Database-->
  <RelaySystemMode>Database</RelaySystemMode>
``` 

Bear in mind that the access to the HD is slower than the access to the RAM memory so other issues may arise if there are a lot of players connected to the server. 

You can also specify the rate at which the packets are stored in the following section:

```XML
  <!--Interval for saving POSITION and FLIGHTSTATE updates IN THE SERVER so they are later sent to the OTHER players in the past. Lower number => smoother movement but as you're saving more position updates, then more memory will be required-->
  <RelaySaveIntervalMs>1000</RelaySaveIntervalMs>
``` 

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Memory-usage?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)
