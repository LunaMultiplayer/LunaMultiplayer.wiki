# Time warping ideas:

Right now when you connect your planetarium time is synced with the server time with the TimeSyncerSystem.

Once you warp, you create your own subspace and now your planetarium time is computed as: 
serverTime + extratime defined by your subspace id.

---

## Example:
You connect and the server time is "Day 1, 06:30:00"

You warp at 2x for 5 seconds so your time is "Day 1, 06:30:10".

You send a message to the server specifying your new time.

A subspace is created in the server as follows: {subspaceid, player_time - server time}

In this example it would be: {1, 10} (subspace id = 1, 10 seconds in the future)

This subspace information is sent to your computer by the server so now your subspace id = 1 and your planetarium time is computed as:
"Day 1, 06:30:00" (server time) + 10 seconds (taken from the subspace dictionary) = "Day 1, 06:30:10"

The original idea was that you warp during an interplanetary trip and once you reach your destination and you are in a stable orbit you can go back to the server time. This would cause the planets to go back in their orbits but as you are in a stable orbit nothing bad "should" happen.

Also note that only the vessels in the SAME subspace are drawn.


## Problems:
1) While in a subspace, you can't see other ships.  This makes using timewarp for docking rendezvous very difficult.  When you leave timewarp and sync, the ships don't reappear.
  * Possible mitigation for this is to show the ships in other subspaces at their projected point in time, but "phased" out so you can't interact with them.

2) If you're not in orbit when you sync time with the server, the planets may shift, which would make extended trips impossible.  You would have to complete all trips before syncing with server time (think: multiple gravity assists for grand tours, etc).  This limits you to do trips with only 1 vessel at a time and only sync back once the orbit is stable or you are grounded.

3) Flying with friends can be complicated and difficult.  Neither can timewarp without going into a subspace which causes them to disappear from the main subspace.  Both people must sync back to server time before they could attempt docking.

## Possible solutions:

1) Interpolate what the other vessels do between the time warp.

####Example: 

- Vessel X is at position (0,0,0) on day 1. And **STARTS** warping.
- Vessel X **STOPS** warping on day 100 and is at position (1000,0,0).
- Vessel X do some maneuvers and ends up at position (1000,1,1) on day 101.

That would mean that the interpolation duration must be of 100 days and it must move at a speed of 10 points/day.
The other players that are at Day 1 would see the ship going forward in a vector towards (1000,0,0) until day 100.
From day 100 we would have to reproduce all the vessel X movements

####Limitations: 
- This would not allow to time travel backwards.
- The "revert to launch" could create some kind of time paradox although if that's the case just remove the vessel.
- After day 100, we would have to save in a buffer all the vessel actions and reproduce them to the other clients.
Bear in mind that a vessel action is sent at a default rate of 30ms so that would mean that we need some kind of database on the server (MongoDB maybe?)

## Existing bugs:
1) When you sync to server time, the ship can move slightly, which screws up precise maneuvers.

2) When you sync time, other ships don't show up until you disconnect and reconnect to the server.