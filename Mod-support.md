### Mods are NOT officially supported on LMP

Being said that, most part mods and mods that don't modify KSP to the extreme should work (Mechjeb, Kerbal engineer, etc) if they are correctly handled in the [server mod file](./Mod-file)

**Bear in mind that if you use a dlc/mod part and another player don't have that dlc/mod installed he won't be able to see your vessel!**

Known mods that do not work:

- BDArmory: We need a LMP-BDA-Sync mod that syncs all the events when firing weapons and such between players. There are not plans to implement that from LMP team in short term. **Important: There is LMP-BDA Plugin! [link](https://github.com/jrodrigv/BDAMultiplayer/releases)**

- USI or any other life support mods do not work as there are too many things to sync between players and someone should code a specific plugin for it

- Kethane or other resource mods. Untested but they may have issues if resources are shared between players

- Kerbal Konstructs. Seems like the settings cannot be synced (focus last launchsite) and will need someone to code a specific plugin for it

- Procedural Parts. Some players reported [disconnection issues](https://forum.kerbalspaceprogram.com/index.php?/topic/168271-143-luna-multiplayer-lmp-beta/&do=findComment&comment=3386736) when using it

- KSP Recall and thus also TweakScale: KSP Recall adds tons of "hidden resources" to vessels which overflow the maximum possible message size and cause vessel sync to fail.

For more information:
- See Working [Mods testing page](./Mod-testing) and [List of working mods](./Supported-mods)

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Mod-support?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)