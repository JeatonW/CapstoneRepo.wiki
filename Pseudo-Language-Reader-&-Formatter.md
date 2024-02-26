**Reader.py**
* The core of the pseudo language reader.
* Contains a TreeNode data structure class to allow for a more convenient storage method for each line of code in the user-created script.
* What it does:
1. Reads a given file.
2. Counts the number of tabs before each line, and remembers the line number of each "command". Converts each line of script into these commands using the CommandFormatter. 
3. Fills the tree with these commands in order. 
4. Evokes the solve function of each command in order. Currently prints the resulting command and values after each solved solution is determined.


**CommandFormatter.py**

* Takes in a singular line of code at a time, evaluates its syntax, evokes the equation solver when necessary, and converts the line of code into something useable; a command type, and the solved values of equations used in script's variable declarations and function parameters.
* Contains a parent class "Formatted Command", and many children classes for each of the possible commands that can be used in a user-created script. 
* Possible commands (children classes):
1. Variable Declaration (assigns a script variable to a value)
2. If statement (unfinished)
3. While loop (unfinished)
4. For loop (unfinished)
5. Paste function (pastes a string)
6. Highlight function (highlights x characters of text starting at the current cursor position)
7. Start cursor function (moves the cursor according to where the cursor originally was upon starting the script)
8. Move Cursor function (moves the cursor according to where it currently is)
9. Script begin (head of the three in the Reader file)
10. HotKey declaration (determines what keys must be pressed for a script to execute) (unfinished)
11. Language statement (determines if the following code should be executed based on what language the user is coding in) (unfinished)
* All of these commands have a syntax checking method, as well as an equation solving method.


**EquationSolver.py**
* Takes a mathematical equation in the form of a string and converts it into a float value.


**StringSolver.py**
* Takes an equation that involves combining several strings together and returns a complete string.


**ComparisonSolver.py**
* Takes in a comparison equation as a string and returns 1 (True) or 0 (False).


**LinkedList.py**
* A two-way traversable linked list, used for solving equations.


**VariableDictionary.py**
* A class containing a static dictionary that remembers the values of variables in the script.


**pseudolang.txt & exampleEquations.txt**
* pseudolang.txt contains examples of scripts that a user may have created on their own.
* exampleEquations.txt contains a couple of examples of various functions that a user may use in a script, and various equations that may be written.