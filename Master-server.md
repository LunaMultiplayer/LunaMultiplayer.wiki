LMP uses a system called "Nat punchtrough" in order to connect clients and servers.
This system allows people to host LMP games and become a **server** without having to open specific ports in their routers.

Basically the **servers** anounce themselves to a **master server** and **clients** ask that **master server** what servers are announced.

Once a **client** choose a **server**, the **master server** introduce each other so they are connected.

**This master server needs to have an open port** as otherwise it woud not be possible to query or register servers against it.

[This file](https://github.com/gavazquez/LunaMultiPlayer/blob/master/MasterServersList/MasterServersList.txt) in the repo hold a list of all the master servers currently available. It would be nice to have more servers as it will allow 24h support but to do that we need people that can have a computer turned on 24h and with an specific port open. If you are willing to contribute as a Master server please let me know either by opening an issue o by a push request to that file so I can list you.




