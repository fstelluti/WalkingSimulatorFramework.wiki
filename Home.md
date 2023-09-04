Welcome to the Walking Simulator Framework wiki!

# Unity Package setup method

* Create a new project and install the Universal RP and Input System packages (from the Package Manager)
* In Edit -> Project Settings -> Player, change **Active Input Handling** to: Input System Package (New) and API compatibility level to .NET 4.x (currently just .NET framework)
* Install both the **Naughty Attribute**s and **SmartData** Unity Packages (see links in Credits)
* TextMesh Pro might also prompt to import some assets (this is required)
* Delete the default scene camera
* Import the **WalkingSimFrameworkBeta.unitypackage** from the Releases section

**Note:** The UI related scripts (in UI_System) are included in the package for reference, but they still need custom UI elements to work and might not be suitable for all cases. See the sample scene in the project itself for an example. 

## Controls (input):

* To see the input controls at any time open the **WalkingSimActionMap**
* Currently keyboard/mouse and controllers should work.
* Note that **WalkingSimActionMap** is encapsulated within the **InputActionWrapper** class. Any modifications to the current Action Map should only need changes reflected in the **InputActionWrapper** class. Any new inputs will still need modifications to other classes in the code itself.

## Setting up the Universal Render Pipeline (URP):

* The Universal Render Pipeline is used to add item highlights. 
* Create a URP asset in the project: **Create -> Rendering -> Universal Render Pipeline -> Pipeline asset (forward renderer)**
  * If using a new URP project, go directly to **Edit > Project Settings... > Graphics**, select the pipeline asset, then skip to the last step (adding the Renderer Objects feature). Otherwise, try to create another URP asset and see if adding a Renderer Objects feature works. 
* Add this asset in: **Edit > Project Settings... > Graphics**
* If materials are pink then the shaders may need to be upgraded. Go to: **Edit > Render Pipeline > Universal Render Pipeline** and select either **Upgrade Project Materials to URP Materials or Upgrade Selected Materials to URP Materials**.
* [More details here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/InstallURPIntoAProject.html)
* Click on the newly created URP asset (forward renderer asset) and click on **Add Renderer Feature -> Renderer objects** then give it a name and change the layer mask to ‘Highlight’ (create the layer with this name if needed). Then add a material used for the highlight in the Overrides section. 

***

## First person controller setup

- [Configuration for the First Person Controller (FP controller)](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/First-Person-Controller)

***

##  Interactable Item settings

- [Interactable Item overview](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Interactable-Item-overview)
- [Interactable Base](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/InteractableBase----Common-settings)
- [ExaminableItemBase](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/ExaminableItem-Base)
- [OpenableBase](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/OpenableBase)

## Inventory settings

- [Inventory settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Inventory-Settings)
- [Equipment settings](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Equipment-Settings)

## Item types

- [SimpleUseItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/SimpleUseItem)
- [AnimatedExaminableItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/AnimatedExaminableItem)
- [QuickExaminableItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/QuickExaminableItem)
- [SlideableOpenItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/SlideableOpenItem)
- [RotateableOpenItem](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/RotateableOpenItem)
- [Linked openable item](https://github.com/fstelluti/WalkingSimulatorFramework/wiki/Linked--Item-setup)
