Equipment Event Info - Section used to configure what other equipment items can be **used on the item itself**.

![image](https://user-images.githubusercontent.com/10926088/146654663-46c7c9fa-3204-4522-a7a9-7d0458d80594.png)

* Equipment item type - Smart Data (String const) that should be the same as the one defined in the Inventory item scriptable object (see [Inventory settings section](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Inventory-Settings))
* Equipment Item Var - Smart Data variable used to sync with a UI (internally contains the item sprite, description, and type info). Created via:

![image](https://user-images.githubusercontent.com/10926088/146654690-4c1d8ccb-ca90-4313-8e5a-62b4d9ff48e2.png)

* Equipment Spawn location -  (Optional) Location to spawn equipment item when used
* Equipment Spawn item -  (Optional) Item to be spawned at the equipment spawn location. **Warning**: Needs to be a prefab for the item that is used and that isn't in the scene, else it will be destroyed and won’t be able to spawn.
* Should disable item - If the item can be interacted with again after spawning.
* On equipment Item used event - (Optional) Event that is called when the correct equipment is used on this item. This is the same type as in the InteractableBase  - Item Interact Event





