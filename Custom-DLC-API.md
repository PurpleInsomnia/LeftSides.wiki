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

## Editing Existing Menus With Hscript
in your DLC's `states` folder, make a new folder called what state you want to edit. (ex: If I want to edit the main menu, I would need to make a folder called `MainMenuState`).

# Meta Files
Meta files are JSON files that manipulate the game into doing certain stuff.

~ [Template Meta File](https://raw.githubusercontent.com/PurpleInsomnia/LeftSidesAPIShit/main/WIKI/templateMetaFile) ~


## Meta Variables
- _**wardrobeEnabled**_: Decides wether the song can use the skin selected by the player in the wardrobe. (ex: Tutorial has this value set to false, because some Tess skins have *no* singing animations)
- _**loadingDirectory**_: A string value used for where to look for loading screens and tips. (ex: If I want to use a loading screen at `mods/[DLC]/images/loading/coolName/loadingScreen.png`, I would do `"loadingDirectory": "coolName"`)
- _**pauseMusic**_: The pause music by string. Default is set to "breakfast".
- _**strumSkins**_: Sets custom note skins for different characters. must be the image name. (ex: `"dad": "NOTE_Assets"`)
- _**ratingPack**_: Sets the rating skins. The string MUST be a folder in `images/ratingPacks`.
- _**songInfoType**_: Can either be `default` or `custom`. (Custom song info's MUST be stored in "images/songInfo")

# Song Lists

## Custom Song List For "The Monster's Lair"
Copy the file `assets/data/MonsterLairLists.json` into your DLC's `data` folder.

`listNames` is the section's name. `lists` is the list of songs within a section.

# Custom Menus, Sub Menus, Game Overs and more

## Creating A Menu
Different menus can be hot wired to custom menus.

Here are the main ones:
- `main-menu` (MainMenuState)
- `story-menu` (StoryMenuState)
- `freeplay` (FunnyFreeplayState)

To make a custom menu, make a new hscript file in your DLC's `states` folder. (ex: `mods/[DLC]/states/main-menu.hxs`)

## Switching To Custom Menus

To switch to a custom menu, call this: `MusicBeatState.switchState(new CustomState(Paths.getModFile("states/[PATH].hxs")));`

## Opening Custom Sub Menus

To open a custom substate, call this: `openSubState(new CustomSubState("script"));`

## Custom Game Overs

To set a custom game over screen, go to any song exclusive script.
(For Lua): `setProperty("gameoverscript", [NAME]);`
(For Hscript): `lePlayState.gameoverscript = [NAME];`

Then make a file at `mods/[DLC]/gameover/[NAME].lua` (or .hxs, whatever you're comfortable with.)

[Template Game Over (LUA)](https://raw.githubusercontent.com/PurpleInsomnia/LeftSidesAPIShit/main/WIKI/templateGameOverLua)

[Template Game Over (HSCRIPT)](https://raw.githubusercontent.com/PurpleInsomnia/LeftSidesAPIShit/main/WIKI/templateGameOverHscript)

# Custom UI
## Custom Strum Skins
In your DLC's `data` folder, make a new file called `skinList.txt`.

For every line, you put down very specific data formatted like this: `name|path|splashPath`
So, if I have files called `funkinNOTE_Assets` and `funkinNoteSplashes`, I will need to add this to the text file.
(The name is for the strum skin's name in the customize menu)

`Funkin Notes|funkinNOTE_Assets|funkinNoteSplashes`
## Custom Cinematic Bars
In your DLC's `data` folder, make a new file called `barList.txt`.

If I want to load a bar that's in `mods/[DLC]/images/cinematicBars/mycoolbar.png`

I will put this in the text file: `mycoolbar`
## Custom Rating Packs
In your DLC's `data` folder, make a new file called `ratingList.txt`.

How to import custom ratings
1. Place all rating images into a folder, (+ Pixel Variants if they exist).
2. Place the folder in `mods/[DLC]/images/ratingPacks`

Place the folder's name in the text file.
# Custom Soundtracks

In your DLC's `soundtracks` folder, make a new folder, and call it whatever you want. (Remember that the game sorts DLC soundtracks by name)
In here put your `data.json` file and your `cover.png` file in here.

The cover **must** be 250 x 250 px.

[Template Soundtrack Data](https://raw.githubusercontent.com/PurpleInsomnia/LeftSidesAPIShit/main/WIKI/sountrackTemplate)

# Custom Trophies

In your DLC's `trophies` folder, make a new file called `data.json`

- `sectionName`: What the name of the section in the trophies menu should be.
- `trophies`: An array that controls which trophies are in the DLC.

[TEMPLATE TROPHIES DATA](https://raw.githubusercontent.com/PurpleInsomnia/LeftSidesAPIShit/main/WIKI/templateTrophyData.json)

In your DLC's `images/achievements` folder, make a 150 x 150px icon titled `cover.png` this is the display icon for the trophy menu.
You also put a trophy's icon in this folder, too.

# Animated dialogue portraits.

In your DLC's `dialogue/ports/[CHARACTER]` folder, make your portrait image. Each frame needs to be on the *same* image. (NO XML FILES AND NO SPACE INBETWEEN FRAMES!!)

Then, make a .json file with the same name. (ex: `dialogue/ports/[CHARACTER]/default.png` and `dialogue/ports/[CHARACTER]/default.json`)

For how to use the .json file:
- `dimensions`: An array that sets the width and height for each frame. (note: if frame 2 is bigger than frame 1, the game will crash, so keep all your frames the same size please.). (ex: `"dimensions": [409, 245]`)
- `fps`: How many frames per second the animation play at. (ex: `"fps": 24`)
- `loops`: Sets whether the animation loops or not. (ex: `"loops": true`)

If you want to use XML files instead, remove the `dimensions` field entirely. The xml file should ONLY contain one animation. And should be called `animation` in the XML file.