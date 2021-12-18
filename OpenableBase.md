This is the base for any item that can be opened interactively, add one of the child scripts below to gain specific functionality. 

The common attributes are:

![image](https://user-images.githubusercontent.com/10926088/146655046-dc64b14f-835e-4641-a47c-a93b27861ca8.png)

* Is Locked - Should the item start off in a locked state (see the [Equipment settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Equipment-Settings) section if want to be able to use an item, like a key, to unlock it).
* Locked/Open/Closed text - Crosshair text for each state (optional)
* Is Linked - When want more than one item to open at the same link (ex double doors). See the [Linked openable item](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Linked--Item-setup) setup section
* Opening curve - Curve to control the opening/closing animation
* Opening transition duration - How long the opening animation should last

This item type requires a bit more setup. See the sections on the child scripts (**SlideableOpenItem** or **RotateableOpenItem**) for more details and/or refer to the already configured items in the sample scene for examples.