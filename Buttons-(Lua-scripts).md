# Making a button

On your script call this function **makeLuaButton(tag, image, X, Y, widthheight)**

* Tag is a string value. (EX: "mybutton")
* Image is a string value referencing the image path the button should load. (EX: "buttons/button")
* X is the button's point on the X axis
* Y is the button's point on the Y axis
* widthheight is a string value determining how big each frame of the buttons should be. **Your button only needs 3 frames: idle, the mouse is hovering over and clicked.** So if each frame is 150 pixels long and 75 pixels tall, I put **"150|75"** as my value

If done correctly you should have something like this: **makeLuaButton("mybutton", "buttons/button", 0, 0, "150|75")**

# Reloading a button's image

On your script call this function **loadButtonGraphic(tag, image, width, height)**
* Tag is a string value, being the name of a button that you have already made. (EX: "mybutton")
* Image is a string value determining the image path of the new button. (EX: "buttons/button2")
* Width is how long each frame should be. (EX: 150)
* Height is how tall each frame should be (EX: 75)

If done correctly, you should have something like this: **loadButtonGraphic("mybutton", "buttons/button2", 150, 75)**

# Adding & Removing buttons

To add a button, call this: **addLuaButton(tag, front)**

* Tag is a string value, being the name of a button that you have already made. (EX: "mybutton")
* Front is a boolean value, deciding wether it should be in front of the characters or not (If your button is on camHUD, then it tells wether the button is in front of the notes or not) (EX: true)

If done correctly, you should have something like this: **addLuaButton("mybutton", true)**


To remove a button, call this **removeLuaButton(tag, destroy)**

* Tag is a string value, being the name of a button that you have already made. (EX: "mybutton")
* Destroy is a boolean value, deciding wether the button shall be deleted from existance. If you want to add it later, set this to **false**. If not, set it to **true**

If done correctly, you should have something like this: **removeLuaButton("mybutton", false)**