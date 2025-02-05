# Workout Selection:
## Description


## AI Workout Selection


## Manual Workout Selection


## Playlist Creation



















# Take a Break:
## Description
A left-hand bound popup menu will appear after a set period of time (default = 45 minutes) that encourages the player to take a break. The player can continue and reset the timer or quit the game by pressing the corresponding button on the popup menu. 

## Components 
### Game Objects
* **Hand Break Reminder**: A canvas that contains the menu panel, text, and buttons for the take a break popup screen. Can be found in Hierarchy of the "Coaching" scene under: /'XR Origin (XR Rig) (1)'/'Camera Offset'/'Left Controller'

* **Break Popup**: An empty game object that holds a script to manage the canvas

### Scripts
* **Quit_Game**: Quits the game when the quit button is pressed.

* **Break_popup**: Manages the appearance and disappearance of the “take a break” screen. Uses coroutines to set an initial timer that the screen appears after and then resets the timer if the player chooses to continue. Attached to the **Break Popup** game object. 
