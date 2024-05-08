# Installation
Simply clone the repository to your local desktop then run the ModernDesign.sln file.

# How to Create your Hotkey(s)

## Please note that you should not include the TAB key nor the ESC key into any of your hotkeys. These are reserved keys.
## Navigate to the CreateScript Button: Locate and click on the CreateScript button. This will open a text box where you can start writing your script.

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/801ef1da-af3e-45d9-bd0b-ed7b792c05e8)

## This image shows what CreateScript should open into:

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/db536186-aa3b-47b9-b4f1-1ad8d1cea8e8)


## You then need to assign which keys you want to combine into a hotkey.  The formatting of the keys is very sensitive. Below we will create a hotkey using CTRL_L, ALT_L, and H, with “L” signifying the “left” version of ctrl and alt.

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/23cc0bb5-24ff-42d6-9f2a-9a99945d90a1)

## We then want to type what we would like our hotkey to paste when it is pressed. For this example, we will be pasting a for loop in python using paste("for i in range(0,0):").

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/9d29ba35-8819-44f8-9447-9943ed323854)

## Specify where the insertion point should be located after the hotkey is pressed. For our example, we want it to be positioned at the fourth space before the variable "i". Use startCursor(4,0) to achieve this. After setting the insertion point, we want to highlight one space to the right, in order to highlight the variable using the highlight function.

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/4207eb0c-82a1-4cf7-b5ad-a96af4fa303a)

## To ensure the insertion point remains unchanged, create an exit point. Use the M1 (left-click) action to exit the program if a left-click is pressed.

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/462e775c-4ccc-4387-97c9-8a14f8f60220)

## Determine how the insertion point should move when the TAB key is pressed. In our example, we want to move it to the next variable. Since the distance from the variable "i" to the first variable inside the range() function is 10 spaces, use moveCursor(10,0) to move the insertion point and then highlight the space.

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/4f33253e-0e5c-43c9-aaa7-8903ca4a5e8a)

## Similarly, in order to get to the next variable within the range(), we simply change the values within the moveCursor function. For this example, we simply change it to be moveCursor(1,0) and then highlight the space to the right with highlight(1).  

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/3683081f-4a40-4c83-ad61-329774b43fa3)

## Modify the startCursor and highlight functions based on your specific needs. If you know the distance between where you want the cursor to move, you can easily adjust these functions to fit.


### Once you have finished writing your hotkeys, press the save button to save it within your system.
### To load the file, press the Load Script Button and open your script file. This will check for formatting issues and ultimately run the hotkey system!


### If you have formatted the key properly, it should run similarly to the follow: 
![](https://cdn.discordapp.com/attachments/1194019915108208714/1237114736844210318/examplegif.gif?ex=663bc9e1&is=663a7861&hm=32eb521757ee6299199dd3682835b71d2fd2e432cbb82e74157c5eaf5ccf57c2&)
## Disclaimer: If your functions are not displaying properly, ensure that when you are finished with the program you either press the 'ESC' key to exit the script or click the logo in your desktray and stop the listener.