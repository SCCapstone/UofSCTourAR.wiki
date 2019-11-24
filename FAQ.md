# Common Bugs and Fixes

## Metal Shader Error in XCode:
Highly likely to see this error on macOS Catalina, due to a compiler error with the metal shader of Catalina. Due to this, you need to: change the Color Space in the Player Settings from Gamma to Linear and it will work.

# Common Questions
## How to configure a button to switch scenes:
1. Drag the scene switching C# file onto the Canvas in the current scene, it will now show Scene Switcher in the bottom right of the Inspector when you select the Canvas.
2. Click the button and drag the Canvas object of that scene into the onClick() method.
3. In the top right corner of the onClick section while you have the button selected, click the dropdown and then --> SceneLoader --> Scene Change (string)
4. Then in the text field that pops up below add the name of the scene you want to switch to.
5. Profit.