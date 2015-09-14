# Getting start with SharpTUI

Notes:
View the readme for setup instructions.  
Be sure to add "`Using SharpTUI; using SharpTUI.Kernal32;`"

"`ScreenDriver.Init(int MaxScreens)`" Should be the first line of code from STUI in your project, if it's not then something will go wrong!

After initializing STUI you will then need to create a new screen with "`ScreenDriver.newScreen(string screenName)`". The string screen name will be used to reference your screen with other methods from ScreenDriver! 

To add a component to the screen you have created you need to use the following "`ScreenDriver.addComponent(string screenName, Component)`", this will create a new component on the screen string screenName.

In order to show your components you need to run "`ScreenDriver.render()`" in a loop.