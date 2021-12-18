Use this script for any items that should be examined with minimal or no to and from animations. 

Specific options for this script: 

![image](https://user-images.githubusercontent.com/10926088/146654996-34954aba-bdbc-4ef9-95e6-5d7ce4ff72c9.png)

* Movement to camera anim speed - How fast item should move from the bottom of the screen to the center of the camera view
* Enable animations - Enables movement animation. Disable to have instantaneous selection.

**Note**: If the game object that uses this script has a collider (that isn’t a trigger), then it could cause problems by knocking the player out of the way.  

**Reminder**: Any item that uses these scripts must add the Input Action Map Data - see: [Interactable Base](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/InteractableBase----Common-settings)