Here is a simple UML diagram of the interactable item type architecture:

![WalkingSimUML](https://user-images.githubusercontent.com/10926088/146654184-7d130618-7140-43a0-92de-126628749b4e.jpg)

The scripts available to construct items that can be interacted with in some fashion are listed below:

* [SimpleUseItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/SimpleUseItem) - Used for static items, switches, pickups, etc
* [AnimatedExaminableItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/AnimatedExaminableItem) - Used for examining items with animations to move it in front of the player and back to the original position.
* [QuickExaminableItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/QuickExaminableItem) - Used for examining items with limited or no animations to move it in front of the player and back to the original position.
* [RotateableOpenItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/RotateableOpenItem) - Used for items that can be 'opened' by rotating them, such as most regular doors.
* [SlideableOpenItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/SlideableOpenItem) - Used for items that can slide forward and backwards, such as drawers or sliding doors

A more detailed explanation of each item type will be provided in their respective pages. Most options in these scripts have tooltips and hopefully will be clear when setting them.

## Inputs

To see the input map, just open the included **WalkingSimActionMap** asset.
For example, to interact with an item or put it back, click E and to open/close the inventory (when using the sample scene), use I. The other controls are standard. 

See the provided sample scene included in the project for specific examples. Experimenting with the settings is also recommended.

