# Shaders
## addShader(type:String, arg:String, name:String)
Adds a new shader to the game.
`type` - How the shader will be used.
[SHADER TYPES]: `camera` (Applies to a camera), `dynamic/sprite/text/dy` (Whichever one you use out of these four is applied to an object.)

`arg` - An argument for the complier based on the shader type.
[CAMERA ARGUMENTS]: `game/hud/other` (The camera to be applied to.)
[OBJECT ARGUMENTS]: The argument is going to be the object's variable name/lua sprite tag. (EX: If I want to apply a shader to the player, I would just use `boyfriend` as my argument, as that's the player sprite's variable name.)

`name` - The kind of shader to use.
[SHADER NAMES]: `crt, grain, tiltshift, tv, vcr, pixelate`

EX for a VCR Effect: `addShader("camera", "game", "vcr")`

## setTVZoom(zoom:Float, pos:Int)
[ONLY USED FOR THE `tv` typed shader]
`zoom` - The zoom to set to.

`pos` - The position of the TV shader in the array. (EX: If the first shader in my added shader list is a TV shader, I would make this value `0`)

## removeShader(pos:Int)
`pos` - The position of the shader in the array. (EX: If I want to remove the first shader in my added shader list, I would make this value `0`)

# System
## error(message:String, title:String)
Shows an error box with a message displaying.

`message` - Message to display.

`title` - Error window title. (OPTIONAL)

## textFile(content:String, title:String)
Saves a text file named `title` to your desktop, containing `content`.

Ex: `textFile("hello world!!!", "test")` 

## openFile(path:String)
Opens a file from `path`

Ex: `openFile("assets/images/lol.png")`

# Utility
## setLength(newLength:Float)
Sets the songs length in milliseconds to `newLength`.

Ex: `setLength(1.100)`. This sets the song's length to 1.1 seconds.

## healthTween(time:Float, health:Float)
Tweens your current health to `health` for the duration of `time`.

Ex: `healthTween(1, 2)`. This tweens your health from 1 to 2 in 1 second.

## scoreTween(time:Float, score:Int)
Tweens your current score to `score` for the duration of `time`.

Ex: `healthTween(1, 2000)`. This tweens your score from 0 to 2000 in 1 second.

## setHealthBarColor(color1:String, color2:String)
Sets the health bar's colours with hex decimal.

`color1` - Opponent

`color2` - Player

Ex: `setHealthBarColor("FFFFFF", "000000")`