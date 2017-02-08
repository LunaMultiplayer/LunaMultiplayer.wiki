How to debug LMP in visual studio 2015

Original link:
http://forum.kerbalspaceprogram.com/index.php?/topic/102909-ksp-plugin-debugging-and-profiling-for-visual-studio-and-monodevelop-on-all-os/

Version of unity for KSP 1.2.2: 5.4.0p4
Link: https://unity3d.com/es/unity/qa/patch-releases?version=5.4

----------------------------------------------------------

First of all you need the Tools for Unity extension (also free). Get the one for your VS version and install it.
https://www.visualstudio.com/features/unitytools-vs

1- Copy KSP_x64_Dbg.exe from the folder "LunaMultiPlayer\External\HowToDebugLMP" to your KSP directory (example: D:\Steam\SteamApps\common\Kerbal Space Program\)

2- Open a command prompt in that directory (shift right clic in the empty space of the explorer and select "open command window here". In it enter the command "mklink /J KSP_x64_Dbg_Data KSP_x64_Data". 
   You will now have a KSP_x64_Dbg_Data that points to the stock KSP_x64_Data.

3- Put the PlayerConnectionConfigFile in the KSP_x64_Data directory (it makes the mono debugger starts its listening port)

4- Launch KSP with the KSP_x64_Dbg.exe

5- Attach to the correct unity instance using the Debug->Attach to unity debugger option from Visual studio