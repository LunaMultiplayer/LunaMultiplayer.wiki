Before trying to run a server on a raspberry pi it's recommended that you have a clear knowledge of how to run a server on a normal computer.

To do so follow [this](./Create-a-server) manual

---

Some considerations for running a server on a rpi:

Whenever a player is in the **future** his position coordinates will be stored **in the server** and relayed to the other clients when the other clients are at the same time as when that coordinate was received.

This means that you might clog the rpi RAM if there are many players in future subspaces!

To solve this please study the "RelaySettings.xml" file located in the Config folder.

- Be sure that you have the relay mode set to **Database** this is **very** important as the rpi doesn't have too much ram.

- Also consider increaseing the RelaySaveIntervalMs value to something like 10000 to store positions only every 10 seconds for example. Bear in mind that the movement will be less precise tough!

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Running-a-server-in-a-rpi?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)
