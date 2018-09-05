## Time warping:

Right now when you connect your planetarium time is synced with a NTP server time with the TimeSyncerSystem.

Once you warp, you create your own subspace and now your planetarium time is computed as: 
serverTime + extratime defined by your subspace id.

#### Example:
You connect and the server time is "Day 1, 06:30:00"

You warp at 2x for 5 seconds so your time is "Day 1, 06:30:10".

You send a message to the server specifying your new time.

A subspace is created in the server as follows: {subspaceid, player_time - server time}

In this example it would be: {1, 10} (subspace id = 1, 10 seconds in the future)

This subspace information is sent to your computer by the server so now your subspace id = 1 and your planetarium time is computed as:
"Day 1, 06:30:00" (server time) + 10 seconds (taken from the subspace dictionary) = "Day 1, 06:30:10"


---
## Positioning:
Bear in mind that in a multiplayer game the positions of other vessels are kept in place **even if you warp to the future**

#### Example:
You are in position (0,0,0) and another vessel is in position (1,1,1)  
You warp at 10000x so you are now in position (0+a,0+a,0+a)  

In single player the other vessel would be in position (1+a,1+a,1+a) but we cannot replicate that functionality in a multiplayer environment as then everyone would have vessels at different positions, also, we cannot predict where a vessel will be in the future as we don't know what the other players might do, specially during atmospheric flight!  

Aproximate representation from above (X = another vessel, Y = You)  

|          **Action**               |**Position representation**|
| --------------------------------- | ------------------------- |
| Starting position:                | X----Y------------------- |
| After warp in single player:      | --------------X----Y----- |
| After warp in LMP                 | X------------------Y----- |

How does LMP solves this?

- If the other player is in a **stable orbit or escaping** you will see his vessel as in your time (as in single player)
- We cannot do this if the trajectory is suborbital or while in atmosphere as in your time his [true anomally](https://en.wikipedia.org/wiki/True_anomaly) might be inside kerbin's atmosphere!

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Timewarp?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)