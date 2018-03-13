Every time a developer pushes some code to this repo a new build is triggered in [Appveyor](https://ci.appveyor.com/project/gavazquez/lunamultiplayer/branch/master).
This build is more updated than the latest [stable release](../How-to-get-the-latest-version-of-LMP) but it might contain new bugs

This manual describes how to **manually** get a build from appveyor, alternatively, you can get it from "Scott the bot" in the **#build-updates** channel of our [Discord](https://discord.gg/S6bQR5q) server which is far more easy

Also you can use the automatic update of [this repo](https://github.com/LunaMultiplayer/LunaMultiplayerUpdater)

------

1) Go to [this website](https://ci.appveyor.com/project/gavazquez/lunamultiplayer/branch/master) and follow this steps:

2) Check that the latest build is GREEN. This means that the code compiles correctly. Otherwise, press the "History" link and select the latest GREEN build.

3) Now select the configuration you prefer.
- DEBUG builds include more detailed information  about what's running on LMP and should be the preferred selection.
- RELEASE builds have more simple UI and are intended for final releases to the public and non beta testers

![](https://raw.githubusercontent.com/LunaMultiplayer/LunaMultiplayer/master/Documentation/Betatesters/1.png "Step1")

4) Once you've selected the configuration, press the "ARTIFACTS" button

![](https://raw.githubusercontent.com/LunaMultiplayer/LunaMultiplayer/master/Documentation/Betatesters/2.png "Step2")

5) Now download the .zip file that contains the latest build. It doesn't matter wich file you download as both are the same, the only difference is that the first one contains the build number and will be easier to identify if you've downloaded several versions.

![](https://raw.githubusercontent.com/LunaMultiplayer/LunaMultiplayer/master/Documentation/Betatesters/3.png "Step3")

6) Once you've downloaded the file, follow the [installation manual](../How-to-install-LMP) to put the files where they belong

7) If you find a bug while testing, please be sure to report them trough the [issues](../../issues) page