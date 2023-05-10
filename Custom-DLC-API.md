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
## Creating Scripts
Scripts fall into 4 main categories, all 4 support Lua _and_ Hscript:
- _**GLOBAL SCRIPTS**_: All global scripts are placed in your DLC pack's `scripts` folder. (ex: `mods/[DLC]/scripts/test.lua`)
- _**SONG EXCLUSIVE SCRIPTS**_: Scripts that are exclusive to a song. Placed in your DLC's `data/[songname]` folder (ex: `mods/[DLC]/data/test/test.hxs`)
- _**NOTE SKIN SCRIPTS**_: Scripts that are used for loading note types. Placed in your DLC's `custom_notetypes` folder (ex: `mods/[DLC]/custom_notetypes/mynote.lua`)
- _**EVENT SCRIPTS**_: Scripts that are used for events. Placed in your DLC's `custom_events` folder. All events in the 'custom_events' folder must have an accompanying .txt file. (ex: `mods/[DLC]/custom_events/test.hxs` & `mods/[DLC]/custom_events/test.txt`)
## Defining a script to be ENCORE exclusive.
Sometimes, you just want a song exclusive script to be on in Encore Mode. To do this, go to any script in your `data/[songname]` folder and add `-encore` to the name.
## Character Lua Scripts
Character lua scripts are found by putting them in your DLC's `characters` or `characters/encore` folder. (ex: `mods/[DLC]/characters/bf.lua`)


# Scripting (ADVANCED)
## Song Exclusive Events + Notes
In your DLC's `data/[songname]` folder make a `events` folder for events. Or a `notes` folder for notes.

Like so, you put in scripts as if you're putting them in a `custom_events`/`custom_notetypes` folder
(Events need .txt files too)

# Meta Files

# Song Lists

# Custom Menus, Sub Menus, Game Overs and more

# Custom Soundtracks

# Custom UI