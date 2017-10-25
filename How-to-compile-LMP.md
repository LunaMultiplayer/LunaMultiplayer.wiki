1) Download and install Visual Studio 2017 to write and build the dll. Any version will work.  
    You can get the community version [here](https://www.visualstudio.com/es/downloads/)

2) Download and install the unity addon.  
    The tools for unity addin can be found [here](https://visualstudiogallery.msdn.microsoft.com/8d26236e-4a64-4d64-8486-7df95156aba9)

3) Now that you've downloaded the necessary tools, use git to checkout and pull the latest copy of the LunaMultiplayer project.

4) Go to the main folder and double click the LunaMultiPlayer.sln file, opening it in Visual Studio.

5) Adjust the CopyToKSPDirectory.bat file with the correct KSP Directory.  
    The line to edit is: *SET KSPPATH=C:\games\Steam\SteamApps\common\Kerbal Space Program*

6) Copy the Assembly-CSharp.dll file from your Kerbal Installation to External/KSPLibraries.  
    You MUST repeat this process every time KSP is updated. This file is located in  
    *C:\Program Files (x86)\Steam\steamapps\common\Kerbal Space Program\KSP_x64_Data\Managed*

6) Make sure you have Debug mode set in Visual studio at the top.  
    Do not use Release mode as developers only test with Debug.

8) Compile in visual studio by going to build->rebuild project.

9) Once built, the plugin should automatically be updated in your Kerbal Space Program plugins folder.  
    You will need to restart Kerbal Space Program, if it's open.