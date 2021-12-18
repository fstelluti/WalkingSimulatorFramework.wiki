For each RotateableOpenItem or SlideableOpenItem scripts, it is possible to ‘link’ more than one (typically two) so that they both open/close at the same time. This is ideal for double doors of some kind.

## Setup

* Create an empty parent game object and add the MultipleOpenableItemController script to it.
* Then add the objects that contain the openable script to open/close them at the same time (ideally, they should also be added as children)
* Also, make sure that the ‘Is Linked’ option is selected in the scripts

![image](https://user-images.githubusercontent.com/10926088/146655285-cb04d693-1837-43ba-b032-b2367217e442.png)

For example: 

![image](https://user-images.githubusercontent.com/10926088/146655295-a2cdec4b-e460-4eb6-89c2-510fc10a71c5.png)

Again, see the sample scene for examples.

