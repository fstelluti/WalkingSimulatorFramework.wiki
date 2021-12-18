Use this script for items that can be ‘opened’ or moved to and from in one direction.
Ideal for drawers or any kind of sliding door.

## Setup

* The hierarchy needs to be setup similar to the Drawer prefab example

![image](https://user-images.githubusercontent.com/10926088/146655102-a7f6a78a-2f73-44f0-91f3-4e41cb6972eb.png)

> * Drawer is just an empty parent game object
> * DrawerMesh needs to initially be at 0,0,0, relative to the parent and it contains the SlideableOpenItem script
> * Starting and End points are empty game objects that indicate the starting (or closed) and end (opened) positions, respectively. The starting point needs to be a child of the game object with the SlideableOpenItem script.
> * And in the SlideableOpenItem script, they are set here (warnings are given if they are not set):

![image](https://user-images.githubusercontent.com/10926088/146655110-3bf31a0c-c75d-46fe-a887-1de246bdcbdd.png)

Example - Drawer Prefab with starting and end points defined:

![image](https://user-images.githubusercontent.com/10926088/146655118-5ce1d10e-8467-4912-b46b-ecfcdcb91396.png)

**Notes**:

* Slidable items can be set manually to start half opened. They should still open and close normally when interacted with.
* Optionally, could use colliders to impede movement (like with the **RotateableOpenItem** script).
