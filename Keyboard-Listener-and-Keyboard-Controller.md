# Code has changed, no longer up to date. 4/11

#  **keylogger.py**
* Program designed to listen to the keystrokes a user makes
* Necessary for the ability to track keyboard combinations identifiable with a shortcut.
* Built using the pynput library and the time library.
* Core of the Keylogger:

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/9ed78825-f397-473f-9ea8-b7537e5908a1)


###  **What it does**
1. Firstly, the user must have their "script" created in future implementations, but for now any user keystrokes will be written in a user created "commands.txt" file.
2. In its current implementation, the program will wait for three seconds once run to allow the user to get to the window they want to keystrokes to be listened from.
3. Once the program has begun, it will listen to keypresses and write them to a file (current implementation 2/1/2024) to be displayed.
4. The program can be ended at anytime during this duration by simply pressing the 'esc' key.

# **mouse_controller.py**
* Program designed to control the movement of the insertion point within an IDE.
* In order to speed up a potential if-else statement, for example, this program will go through each of the variable names within the loop .
* Allows the user to not have to move their mouse every time they would like to go to the next variable name (ONLY SIMULATED CURRENTLY 2/1/2024)
* Uses the pyautogui, pyperclip, and time libraries

### Currently has simulated implementations with:
* for i in range( , ):

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/dd7a48dd-3052-4c1b-8b53-219e18344443)

* for i in [PLACEHOLDER]:

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/b1e06afa-f82b-4658-8873-e8f86cb1a559)

* while:

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/b99e87af-e705-4e94-8146-c2b4426540bf)

* if [PLACEHOLDER]: 

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/c72f8008-02b6-4f44-87a2-237163c99fc5)

* if-else statement

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/8e77fd92-ad57-40c1-91f4-86b102e8778f)

* if-elif-else statement

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/504bd805-5b79-48b5-a886-39fe62bfaadc)

* break statement contained within a while loop

![image](https://github.com/JeatonW/CapstoneRepo/assets/71781533/089d4798-69cb-41a2-8b77-b0247bd307ef)