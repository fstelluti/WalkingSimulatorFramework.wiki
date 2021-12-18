This is the base for any item that can be examined interactively, add one of the child scripts (**AnimatedExaminableItem** or **QuickExaminableItem**) to gain specific functionality. Open the **WalkingSimActionMap** asset for details on how to rotate the items when examining them. It should just be the awsd keys like for normal movement.

## Setup

* For the **AnimatedExaminableItem** and **QuickExaminableItem** scripts, a mesh renderer is needed (this should be the case anyway), as it is used to get the center point of the mesh when rotating it.
* The orientation (axes) of the model itself is important and must be set before importing the model into Unity to match it’s coordinate system. For example:

![image](https://user-images.githubusercontent.com/10926088/146654847-381db876-6955-4916-a7ba-f38640506c71.png)

> * ‘Up’ direction should be the green arrow (y-axis)
> * ‘Down’ direction should be the blue (z-axis)
> * ‘Left’ direction should be the red axis (x-axis)

Mainly the ‘up’ direction needs to be the green arrow like in the screenshot. In certain cases this would be enough (for example, with a coffee mug, where some left/right rotation is acceptable). But in other cases, like the book in the screenshot, not having all proper axes will flip the book incorrectly (like upside down). Although it is possible that this can be ‘fixed’ by using the Reading Orientation mode.  

* It is also important that the **pivot point** be centered properly, ideally at the geometric center. If not, then offsets can occur when rotating/moving the object towards the player. It should work when the pivot is centered (with respect to the red (x) and blue (z) axes), but at different positions with the green (y axis). For example:

![image](https://user-images.githubusercontent.com/10926088/146654881-5af6bf63-0174-4b34-aa60-60c67139a8f1.png)

* If the item has multiple meshes (via multiple game objects) then the script should be attached to the one that is considered to be the 'center'. And if the other pieces are children to the center one, it should work fine.

### Common attributes

![image](https://user-images.githubusercontent.com/10926088/146654894-83ee507a-5be5-4683-bee0-1b6247d11504.png)

* Distance to camera - How far away the item should be from the camera when examining it. Smaller values are closer.
* Rotation speed - The speed to rotate the item manually
* Enable rotation X limit - Enable restricting the rotation about the horizontal (relative to the screen) axis
* Rotation X Limit - Approximate angle limit rotation on the horizontal (relative to the screen) axis
* Use Reading Orientation - Enable to orient the item so the top faces the camera (like for an open book)). This assumes that the ‘top’ is the Y (green) axis



