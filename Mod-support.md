### Mods are NOT officially supported on LMP

Being said that, most part mods and mods that don't modify KSP to the extreme should work (Mechjeb, Kerbal engineer, etc) if they are correctly handled in the [server mod file](./Mod-file)

**Bear in mind that if you use a DLC/mod part and another player doesn't have that DLC/mod installed, they won't be able to see your vessel!**

Known mods that do not work:

- The standard **BDArmory** mods do not work,  however there is a patched [BDAMultiplayer](https://github.com/jrodrigv/BDAMultiplayer/releases) fork to make it work. It syncs the weapon firing events and such between players.

- USI or any other **life support mods** do not work as there are too many things to sync between players and someone should code a specific plugin for it

- Kethane or other **resource mods**. Untested but they may have issues if resources are shared between players

- **Kerbal Konstructs**. Seems like the settings cannot be synced (focus last launchsite) and will need someone to code a specific plugin for it

- **Procedural Parts**. Some players reported [disconnection issues](https://forum.kerbalspaceprogram.com/index.php?/topic/168271-143-luna-multiplayer-lmp-beta/&do=findComment&comment=3386736) when using it

- **KSP Recall** and thus also TweakScale: KSP Recall adds tons of "hidden resources" to vessels which overflow the maximum possible message size and cause vessel sync to fail.

- For **VesselMover** there are many user reports about it being broken.

For more information:
- See the [Mod testing page](./Mod-testing) and [List of working mods](./Supported-mods)