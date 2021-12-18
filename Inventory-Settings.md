Inventory items are scriptable objects that define data for an item when used in an inventory system.

To create one, in the create menu: 

![image](https://user-images.githubusercontent.com/10926088/146654582-98eeef59-822a-4486-864b-37887d05fcbb.png)

Consumable items have the following settings:

![image](https://user-images.githubusercontent.com/10926088/146654592-30a605d1-bf76-4af6-977c-bcbecf252a16.png)

* Id - Should be unique, used in conjunction with the InventoryData  Scriptable Object to add/remove items (which is set in the Interaction Controller script of the FP controller game object)
* Item Sprite - Image used for displaying in a UI
* Should Destroy Immediately - If item should be destroyed from the scene (typically used for consumable items)
* Auto use - Apply item effects/value immediately. 
* Is Stackable - Can the item stack in the Inventory
* Max Stacks - Maximum number of items in one inventory slot
* Short Description - Description of item (could be displayed in the UI)
* Item Value - Value of item ($ amount, health, etc)

Equipable Items have the exact same settings except that item value is:

![image](https://user-images.githubusercontent.com/10926088/146654613-1f1eba31-f053-4888-b7d2-325c34d62ebe.png)

* Equip Item Type - Smart Data (String const) that defines which equipment item type it represents. See related [Equipment settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Equipment-Settings)

Note items also have the same settings as the consumable items, except item value is:

![image](https://user-images.githubusercontent.com/10926088/146654637-afcd492f-4dc1-44af-b01d-15f34c288083.png)

* Note Description - A text box for the Book/item/etc description. The text supports formatting. 

The Inventory Data scriptable object is used to manage the inventory (see the Interaction Controller script of the FP controller game object). Here are the settings that it can use:

![image](https://user-images.githubusercontent.com/10926088/146654647-5d9520b9-bee5-4c0f-a36a-db55c28fea6b.png)

* Inventory Items - Current inventory (more for debug purposes)
* Inventory full - Message when the inventory is full (optional)
* Wrong Equipment item - Message when the wrong equipment item is used (optional)

**Note**: These are just data containers that do not do much on their own. See the project sample scene for examples on how they can be used with some UI.


