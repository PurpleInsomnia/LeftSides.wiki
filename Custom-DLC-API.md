# Getting Started
## How to make a basic DLC pack
1. In Left Sides, go to the DLC menu.
2. Click the green button at the bottom left of the screen.
3. Enter the DLC's info.

The game _should_ reload the menu automatically. If not, exit and re-enter the menu.

The DLC should be in game!
## Home Menus
If you want your DLC to use the main menu/title screen as it's "home menu" after exiting the DLC menu.
1. Open up the folder `mods/[YOURDLCNAME]` and if the file `home.json` is not in there, make it.
2. Edit the home.json file.

If you want the DLC to use the Main Menu, use this code:
`
{
      "mainMenuAsHome": true
}
`
If you want the DLC to use the Title Screen, use this code:
`
{
      "mainMenuAsHome": false
}
`
## Asset DLCs
Asset DLCs are not like normal DLC packs. They are ALWAYS loaded into the game if they are on.
Making custom skins and such a breeze to create.

Asset DLCs are marked by a file called `isAssetMod.leftSides`.

To make this file, simply open your DLC folder, and make a new file called `isAssetMod.leftSides`.
You do not need to put anything in this file.

# Scripting

# Scripting (ADVANCED)

# Meta Files

# Song Lists

# Custom Menus, Sub Menus, Game Overs and more

# Custom Soundtracks

# Custom UI