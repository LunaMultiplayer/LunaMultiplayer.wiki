KSP was designed for single player so some of the behaviors that you experience in LMP might be different from the single player experience.

## Reverting

The default reverting functionality on KSP implies going back in time. Whenever you spawn a vessel from the editor the game is saved and when you press "revert" that quicksave is loaded.

On LMP we cannot go back in time as that would create time paradoxes so our "revert to flight" functionality implies removing the vessel you're flying at that moment from the server and spawn it again. When "reverting to the editor" we just remove it from the server and give you back the funds if you're in career mode.

This way of working implies a limitation. We cannot allow you to revert vessels from other players or when spectating so **if you enter in a vessel from the track station or you switch to another vessel you won't be able to revert**.

## Quickloading

Loading a savegame implies going back in time. This doesn't make any sense in a multiplayer game since the time must be synced across all the players.

## Pausing

Pausing does not work. You cannot pause a multiplayer game!

## Tourist contracts

Tourist contracts in career mode are not supported. They are very difficult to sync across players as they involve having kerbals in the roster so we just disabled them

## Rescue contracts

Rescue contracts are disabled for several syncing issues. [More details here](https://github.com/LunaMultiplayer/LunaMultiplayer/issues/226#issuecomment-431831526)

## Ground Deployables

Ground deployables vanish when reconnecting to a server, since no vessel is created for them. [More details here](https://github.com/LunaMultiplayer/LunaMultiplayer/issues/308)
