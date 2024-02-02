#  **keylogger.py**
* Program designed to listen to the keystrokes a user makes
* Necessary for the ability to track keyboard combinations identifiable with a shortcut.
* Built using the pynput library and the time library.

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
* for i in [PLACEHOLDER]:
* while:
* if [PLACEHOLDER]: 
* if-else statement
* if-elif-else statement
* break statement contained within a while loop
