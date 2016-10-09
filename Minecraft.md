# Programming with Minecraft

There are  two options:

1. Use the free (as in beer) version of Minecraft on the Raspberry Pi and write code in Python or Java.
2. Install the commercial version of Minecraft on workstation,
then install the ComputerCraft extension
which allows you build a computer plus disk drive and then write Lua code inside the game.

There are a wide variety of material for the Raspberry Pi option on the foundation website.

## Instructions for setting up Computer Craft

Notes:

1. It’s important to run these steps in the order specified.
2. This only works with the full Minecraft install using Linux, OS X or Windows. Not the pocket or Raspberry Pi versions
3. Minecraft software installation can be carried out by an admin account if wanted. But all other steps need to be carried out by each user who wants to play Minecraft/ComputerCraft on the workstation
4. Once you have followed the setup process you can find videos to show how to use Computer Craft. Google is your friend in this case.
5. More  information at http://www.computercraft.info/wiki/Main_Page
6. This material is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.


Steps:

1. If you have never played Minecraft on your computer you need to:
    1. Purchase Minecraft license from https://minecraft.net/store
    2. Install Minecraft
    3. Make sure you have your Minecraft account credentials
2. Log into your workstation as the user who wants to play Minecraft/ComputerCraft
3. If this is the 1st time you are running Minecraft on your computer then:
    1. Start Minecraft
    2. Login into the game with your Minecraft account credentials
    3. Hit “Play” and wait for downloads to complete
    4. When the next screen launches hit “Quit Game”
4. Download the ComputerCraft plugin from http://www.computercraft.info/download/
5. Make a note of the Minecraft version required to support the plugin (1.8.9 in my example)
6. Got to the Forge Download page http://files.minecraftforge.net/
7. Click on the version number you need (1.8)
8. Click on the specific version you need from the list that appears (1.8.9)
9. Now click on the Recommended Version Installer
10. Wait until the “Skip” button appears in the top right corner
11. Press the “Skip” button to start the download
12. Close that browser window or tab
13. Run (e.g. Double click on) the installer file you downloaded to run the Forge Installer
14. Make sure “client” is selected
15. Click “OK” to start the installation
16. Click “OK” when it is finished
17. Start Minecraft
18. At the Launcher front screen in the “Profile” pull down select “Forge”
19. Hit “Play” and wait for downloads to complete
20. When the next screen launches hit “Quit Game”
21. Start Minecraft
22. Select “Edit Profile”
23. Select “Open Game Dir”
24. In the list of directories and files there should be a mods directory.
25. Open the mods directory
26. Move the Computer Craft jar file you downloaded in step 4 into the mods directory using drag and drop or a terminal command e.g.
mv /Users/mary/Downloads/ComputerCraft1.73.jar \ "/Users/mary/Library/Application Support/minecraft/mods"
25. In Minecraft Profile editor hit “Cancel”
26. Hit “Play” and enjoy
27. You can now delete the Forge installer file you downloaded in step 8 above, and the log file it created during the Forge install process

