# Utility functions

* Call **saveData(name, value)** to save data. (Tag is a string value. And value is dynamic, meaning it can be anything.) If I want to save a number I would simply call this function like so: **saveData("mynumber", 1)**

* Call **removeData(tag)** to remove any save data you've added. (EX: **removeData("mynumber")**)

* Call **username()** to return the PC's username. You should call it like this **theUsername = username()**

* Call **swearFilter(input)** to return a kid-friendly, no swearing version of a string. (Input is a String value. And then the function will automatically filter the naughty language. If I have a string called **test** and its contents are "Fuck you", you should call **test = swearFilter(test)**)

* Call **switchToCustomState(name)** to switch to your custom state. (name is the name of your state's Hscript. So if I want to open my custom freeplay menu, I will need to call **switchToCustomState("freeplay")**). 

* Call **setNoteVariable(noteType, noteVariable, value)** to set a note type's variable in an instant! If I want to set my note type's "hitHealth" variable, I will need to call **setNoteVariable("mynotetype", "hitHealth", 2)**

* Call **setCameraSpeed(speed)** to set how fast the camera should move, REMEMBER: lower value = faster. If I want to make the camera half as fast; I will need to call **setCameraSpeed(0.5)**

* Call **setHealthBarColor** to set the health bar colours. If I want the opponent's colour to be black and bf's colour to be white; I will need to call **setHealthBarColor("000000", "FFFFFF")**

* Call **changeIconP1(icon)** or **changeIconP2(icon)** to change the bf or the opponent's icon. Icon is a string value, so if I want to change bf's icon to dad, I will need to call **changeIconP1("dad")**

* Call **setFCRanks(fcName, under10, clear)** to set the FC ranks. All the arguments are string values, so a good example would be this: **setFCRanks("NO MISS!", "ALMOST NO MISS!", "CLOSE!")**