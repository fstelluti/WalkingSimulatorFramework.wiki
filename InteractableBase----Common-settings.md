Every game object with an interactable item script will contain these options, as listed below, of the **InteractableBase** script. Here is an example of an item that uses the **SimpleUseItem** script:

![image](https://user-images.githubusercontent.com/10926088/146654308-5126a0b3-5d53-4a2a-bbcd-12a2ae4fc2f4.png)

* Is Interactable - Enables/Disabled any interaction with the item
* Item Interact Event - Used to set events when interacting with the item:

![image](https://user-images.githubusercontent.com/10926088/146654353-71955035-1ec2-4ea3-a4aa-4bc4c1583ea6.png)

> * Interaction Event Frequency can be set to ONCE, ALWAYS, or TOGGLE (this will add a second event)
> * Activation Event - Unity activation event to fire
> * Activation Event (Only visible using the Toggle mode) - Unity deactivation event to fire
> * Start activated (Only visible using the Toggle mode) - Set to true if want the Toggle event to start activated (i.e. next interaction fire the deactivate event)

* Inventory item - See [Inventory settings section](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Inventory-Settings)
* Equipment Event info - See [Equipment settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Equipment-Settings)
* Item Crosshair Hover info - Settings on how the crosshair changes when hovering over an item. These settings are all optional but for the material, make sure that is is made for UI (unlit):

![image](https://user-images.githubusercontent.com/10926088/146654496-68026a42-6892-4d09-b774-fcae4811001b.png)

* Highlight Item - Used to specify which items should be highlighted with the set layer (see section on the [Universal Render Pipeline](https://github.com/fstelluti/WalkingSimulatorFramework/wiki))
* It takes a SmartData object (**Create -> SmartData -> String -> String Const** to make one) and should have the same value as the highlight layer used for both the item and in the URP Render object:

![image](https://user-images.githubusercontent.com/10926088/146654509-cf1362d0-ef0b-4225-b061-26027f074954.png)
![image](https://user-images.githubusercontent.com/10926088/146654534-563ca578-e506-4e6e-896f-0973597aa397.png)

* Input Action map data - Scriptable object containing a reference to the Input Action map. As in into bar suggests, it is only required for items that change the current input map (i.e. when controls are changed like when examining an item).
* Audio Settings - Play various sounds when using items.
> * **Note**: A temporary game object is created with an AudioSource to play these sounds with playOnAwake set to false and spatialBlend set to 1.0.


