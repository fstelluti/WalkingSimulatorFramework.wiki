#### **P_First_Person_Controller** asset:
![image](https://user-images.githubusercontent.com/10926088/146653947-7f035689-c6e2-488a-b452-5e5bed70c7d4.png)

* Out of the box, basic movements using the FP controller should work without any setup. 
* By default, the FP controller should be in the **Ignore Raycast** layer. If this is changed then it must be in a layer that isn't in the layermask for the Input controller. Else could collide with itself and cause problems.

## FP controller script settings

* Virtually all the settings in this script are identical to the original (see: VeryHotShark's First Person Controller in the credits)
* Except for support for the new Input system, which uses the **Input action map data** asset (already configured).
* The only other parts that (might) need to be changed are the **Ground and Obstacle layer groups**:
![image](https://user-images.githubusercontent.com/10926088/146654025-84b7f716-0a74-45ca-bc7f-55b113a0d3ed.png)
* Assets that are used for the ground (floor) and/or obstacles (like walls or large objects) should have their respective layers set here (and on the assets themselves) to make sure things like head bobbing when jumping work correctly. 

## Interaction controller script settings

![image](https://user-images.githubusercontent.com/10926088/146654043-e2852dc6-c725-419d-b723-1b677c41d521.png)
* Ray cast settings - Control the accuracy of the interactions. 
* Similar to the FP controller script, the Interactable and Highlightable layers need to be set up properly
* To use the highlight item system with the Universal render pipeline, both of these layer groups need to have the ‘Highlight’ (or whichever name was given) layer selected. 
* Crosshair UI - Should be set to the UI that exists already in the FP controller gameobject (as a child)
* Interaction Data - Data containers (Scriptable objects) for the Interaction system and input action map (should already be set)
* Inventory Data - See [Inventory settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Inventory-Settings) section
* **Interactable layers** - Anything that can be interacted with (useable, examinable, etc). Also, include a Blocking layer so that the controller cannot select an item through another one (such as a drawer underneath a table top). This also needs to include the URP Highlight layer (if using), otherwise it will flicker between the highlighted and normal item materials.
* **Highlightable layers** - Any items that should be highlighted. Normally this will be similar to the interactable layers, except it shouldn’t include the Blocking layer.
* **Proximity Highlight settings** - Instead of a per item highlight, this highlights selectable items based on a proximity (radius and max number of items at a time). 

# Camera   

* Most settings related to the camera should be clear and can be changed as needed.
* In the **Camera_Holder** game object, settings like camera smoothing, zoom, sway, and sensitivity can be adjusted:
![image](https://user-images.githubusercontent.com/10926088/146654146-1f6a0e8d-d12c-4f89-80fe-6a7e1fe4acfa.png)
* The **Main Camera** game object holds a script for Perlin noise (small random movements):
![image](https://user-images.githubusercontent.com/10926088/146654142-9c0dadfc-1ceb-4791-8fb0-46d3413cc797.png)

# Crosshair

* The **InteractionUIPanel** handles all UI (text and/or images) that are displayed for the crosshair. 
* The CrosshairImage and CrosshairText are just simple Image and Textmesh pro assets, respectively. 




