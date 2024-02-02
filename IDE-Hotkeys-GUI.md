## test3.py
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#load_users" target="_top">load_users()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#load_settings" target="_top">load_settings()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#save_config" target="_top">save_config()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#login" target="_top">login()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#signup" target="_top">signup()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#class-idehotkeysapp" target="_top">IDEHotkeysApp()</a>

## class IDEHotkeysApp()
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#init" target="_top">__init__()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#create_login_signup_frame" target="_top">create_login_signup_frame()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#perform_login" target="_top">perform_login()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#perform_signup" target="_top">perform_signup()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#create_main_frame" target="_top">create_main_frame()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#load_script" target="_top">load_script()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#create_new_newscript" target="_top">create_new_newscript()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#manage_ides" target="_top">manage_ides()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#go_to_settings" target="_top">go_to_settings()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#create_menu" target="_top">create_menu()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#show_hotkey_help" target="_top">show_hotkey_help()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#save" target="_top">save()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#configure_json" target="_top">configure_json()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#create_settings" target="_top">create_settings()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#general_settings" target="_top">general_settings()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#preferences_settings" target="_top">preferences_settings()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#undo_action" target ="_top">undo_action()</a>
* <a href = "https://github.com/JeatonW/CapstoneRepo/wiki/IDE-Hotkeys-GUI#redo_action" target ="_top">redo_action()</a>

## load_users()
* function to load from our user.json file

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/d236a7e8-6968-4fd3-b651-3c48e0d96fcd)


## load_settings()
* function to load config.json

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/ee9c62a8-ab12-45f4-8d95-11ea555f6105)


## save_config()
* dumps information into config.json


![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/b1d5b768-ccf9-4282-b013-2bf152f0251c)

## login()
* function that pops up a message box and returns a bool

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/92248dd6-fe5b-4629-9f92-009c275d65ed)

## signup()
* will check if the information is in user.json

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/3f39c6ad-03c2-4113-84b6-669a14b1beff)

## __init__()
* where our class begins
* sets the title,geometry, and loads our settings and user
* creates the starting frame

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/f5a9fc7a-7e30-40a3-b58a-98bb5a82e196)

## create_login_signup_frame()
* where the program starts in
* creates the buttons and boxes for this frame

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/6f397f24-3fd4-474b-835d-59df51cb6b76)

## perform_login()
* controls the login button on the main menu
* calls the login() function and checks if the username and password are in the json

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/5bd1bc8c-6c0c-44eb-96c2-e44d3b170305)

## perform_signup()
* adds information from the username and password box to the json file

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/a4d656a8-40e4-4f52-9ac2-7b5b53a19d09)

## create_main_frame()
* loads after logging in
* here 3 buttons are created

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/45d6efb9-331c-488a-9d92-46b99a108897)

## load_script()
* currently unused

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/33d80780-0548-4566-9760-2f817b537086)

## create_new_newscript()
* unused

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/43f5a6ea-35ee-4d0f-8042-053dcf3b6fcb)

## manage_ides()
* unused

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/3d5b0fd7-95a9-4a1f-a5f7-61c2c8862d8f)

## go_to_settings()
*takes you to the create_settings function

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/80012906-b587-4f17-85c2-e74b7c67c239)

## create_menu()
* controls the top menu bar when logging in

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/c57a6509-e86b-4841-a419-8050f64d8a1b)

## show_hotkey_help
*displays a message when clicking help on the top bar

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/46a9fcb6-f81a-4553-9b6a-a4fe23a27ece)

## save()
*saves all information in the settings and writes it to the config

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/baec85f9-45f0-481f-9e44-56e804d0ffb0)

## configure_json()
*calls save_config and writes information to it

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/39af961e-0f2a-4b8f-a56a-46913b5bd92a)

## create_settings()
*makes the whole settings window including the left bar

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/d0ea86ae-471e-4840-ae13-782b8115862e)
![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/e5767537-934f-4cc7-945e-5a3b94b66603)

## general_settings()
* function that is called when the general button in the settings is clicked

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/21cd911e-bfad-4404-807b-662b857dbfb6)

## preferences_settings()
* function that is called when the preferences button in the settings is clicked

![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/e7838f7a-3948-4319-9238-9599248b10ca)


## undo_action()
* a function that allows users to revert the last action they performed within the application. 


![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/402a8699-88ea-414d-92f1-7d98f9c51439)

## redo_action()
* function complements undo_action() by enabling users to reapply actions they've previously undone.


![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/bde443a1-38cb-46ed-9dc2-14d01a710bf3)
