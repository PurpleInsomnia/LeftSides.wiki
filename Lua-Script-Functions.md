# Shaders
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