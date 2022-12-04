# Update Dec. 3, 2022
Mojang now prohibits newer Java versions. Please follow the workaround here: https://bugs.mojang.com/browse/MCL-18306

# The Issue

If you try to launch Minecraft 1.8.9 on an Apple Silicon Mac (with M1/M2 processor), you will be greeted by this error:

<img width="553" alt="Error screen stating Couldn't select a valid version of the
Java runtime to download." src="https://user-images.githubusercontent.com/22475143/186055239-8e9aec3f-c0a7-4d56-8f25-309b5466cde2.png">

# The Cause

This error happens because the Minecraft Launcher detects that the architecture of the computer is ARM64 and tries to download a matching version of Java 8 for this architecture. Such a version doesn't exist, however, so it displays the error.

# The Solution

The 64-bit version of Java runs fine using Rosetta so we have to install that and tell the launcher to use it.

1. Download Java from [here](https://www.java.com/en/download/).
2. Open the installer and follow the instructions to install Java.
3. Open the Minecraft Launcher.
4. Click on the "Installations" tab.
5. Click on the three dots next to your 1.8.9 installation and click "Edit."

<img width="825" alt="Installtions tab of the Minecraft launcher with the edit button under the 1.8.9 installation highlighted" src="https://user-images.githubusercontent.com/22475143/186056365-d9c6ad47-f3c3-40ec-a0ff-3a33a4be4392.png">

6. At the bottom of the popup menu, click "MORE OPTIONS."
7. Paste the following text into the "JAVA EXECUTABLE" box: `/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java`

<img width="1002" alt="Edit Installation popup menu with the above text pasted into the JAVA EXECUTABLE text box" src="https://user-images.githubusercontent.com/22475143/186057236-780eda93-245d-486f-9614-56938fd20153.png">

8. Save your changes
9. Start Minecraft! It should now launch correctly.