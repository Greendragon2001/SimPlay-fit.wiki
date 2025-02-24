# Description
The starting area when a player loads in. From here the player will be able to choose what they intend to do for the day, whether it be working out, checking their stats, creating a workout, or playing the boxing mode.
## Punching Bags
The punching bags are used to redirect to different environments or menus by punching them. They dangle from the ceiling in order to emulate real punching bags. The dangling is accomplished through a mix of joints and collision elements. Also added the ability to play sound using the SceneSwitch script.
## Light Sources
The light sources were made using blender to make the base model and the cone light source in unity. 
## Boxing Ring
The boxing ring is made using different 3D objects in unity. It is a mix of cylinders and a square for the mat.
## SceneSwitch
This code allows an object to switch scenes by colliding with an object that has the tag "Player" after a delay

`if (collision.gameObject.CompareTag("Player"))`


Above checks if what comes in contact is tagged player


`SceneManager.LoadScene(SceneName);`

Above changes the scene to SceneName
