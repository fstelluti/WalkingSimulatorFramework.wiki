Use this script for items that can be ‘opened’ by rotating them, such as most regular doors.But this can be used for anything that requires a rotation around its pivot point for a certain angle.

## Setup

* The hierarchy, as shown with the Door Rotate - Left Prefab,  is fairly simple:

![image](https://user-images.githubusercontent.com/10926088/146655179-2e723b56-3711-4d2b-90db-7512bf12cab7.png)

* Door Rotate - Left is just an empty game object
* DoorMesh contains the **RotateableOpenItem** script and, like with the **SlideableOpenItem** setup, needs to be at 0,0,0, relative to the parent.
* The mesh game object (here DoorMesh) also needs to have a pivot point in the desired position for rotation
* It is also recommended to have a collider so that the rotation stops when the player comes in contact with the item, which can be slightly bigger than the door itself. In this example it looks like this:

![image](https://user-images.githubusercontent.com/10926088/146655201-552764e1-ac3b-41fc-9147-484329207d6e.png)

The specific settings for this script are:

![image](https://user-images.githubusercontent.com/10926088/146655226-6c933d82-e00c-4bac-b499-e7c1dbb56a09.png)

* Pivot Transform - The transform of the desired rotation pivot. This must be the parent transform.
* Total open angle - How far to rotate the item when opening
* Rotation Axis - Which axis to apply the rotation
