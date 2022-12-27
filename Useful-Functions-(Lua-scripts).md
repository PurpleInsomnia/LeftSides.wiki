# Utility functions

* Call **saveData(name, value)** to save data. (Tag is a string value. And value is dynamic, meaning it can be anything.) If I want to save a number I would simply call this function like so: **saveData("mynumber", 1)**

* Call **removeData(tag)** to remove any save data you've added. (EX: **removeData("mynumber")**)

* Call **username()** to return the PC's username. You should call it like this **theUsername = username()**

* Call **swearFilter(input)** to return a kid-friendly, no swearing version of a string. (Input is a String value. And then the function will automatically filter the naughty language. If I have a string called **test** and its contents are "Fuck you", you should call **test = swearFilter(test)**)

* Call **switchToCustomState(name)** to switch to your custom state. (name is the name of your state's Hscript. So if I want to open my custom freeplay menu, I will need to call **switchToCustomState("freeplay")**). 