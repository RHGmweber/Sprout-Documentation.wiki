# Quick Start

[<img width="697" alt="DemoLink_SDE" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/13604af5-caa2-41ca-9f0c-52e5d7bfa9d6">](https://www.youtube.com/watch?v=FuwKSqmlChc&list=PLoSuAR9NLB2jICKdLULJKfKyCdZRC82_k&index=1&t=3sI)

# Creating a Sprout
## In Editor
To open the SproutEditor you can click the Sprout button on the main toolbar. This will create a new Sprout or Open an existing asset if one is selected in the content browser.

## In Level

 Sprouts can be dragged into the level from the ContentBrowser or placed from the PlaceActor menu. Sprouts that are not saved as an asset will be saved with the level they are in.
Sprouts spawned in level work the exact same way that they do in the standalone editor with the benefit of being able to interact with the world.

# Using the Sprout Graph
This is where you will build your Sprout Asset using SproutNodes. Every Sprout starts with a single stem node. Selecting this node lets you change its Modules in the SproutStack.

You can read more [here.](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Graph)
## Sprout Graph Nodes
Notice the icons in the top of the graph node. 

<img width="328" alt="NodeIconBox" src="https://user-images.githubusercontent.com/52838585/179018629-5f75f9fd-ecfa-42be-82e6-16e2382dac24.png">

Use these buttons to : 
* Activate and deactivate this node using the **Activation Checkbox**. 
* Lock the results of the simulation for a given node using the **Lock Menu**. 
* Toggle the visibility of all generated elements for a node using the **Visibility Icon**. 

The node can be **renamed** by triple clicking the name on the node *(we are aware that this should be a double click)*.

## Adding SproutNodes 
You can add branches and leaves to your Sprout by adding new nodes. Right click the graph background or drag off of an existing pin to bring up the node menu.

<img width="803" alt="GraphNodePalette" src="https://user-images.githubusercontent.com/52838585/179019965-be69e472-5851-4581-88c0-e049ecdf5023.png">

Drag off of a pin on the StemNode to add child Branches to the stem. You can adjust the new BranchSproutNode's properties just like the StemNode.

// Gif

SproutNodes can have multiple children. You can add more child nodes using the same output pin as before.

In the GraphNode menu, there are some PresetNodes you can use to quickly build up your Sprout. Add the preset **SmallBranches** to spawn them. This node can now be edited like any other SproutNode in your Graph. These changes will not affect the saved preset node. 

// Gif

BranchSproutNodes and LeafSproutNodes can be turned into presets by right clicking a node and selecting the **Create Preset Node** option.

<img width="644" alt="CreatePreset" src="https://user-images.githubusercontent.com/52838585/179051513-38f22afe-7421-494d-b881-c281d2a613d1.png">

You can add leaves by adding a new LeafSproutNode. These nodes work a little differently then BranchSproutNodes. LeafSproutNodes can't be locked (yet) and they don't simulate after being spawned.

You'll notice there are also some nodes that are listed in the category Other Nodes. These nodes offer advanced behavior that you can read about in the [Sprout Nodes](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Graph#modifier-nodes).

# Using the Sprout Stack

This is where you will edit, add, remove, and rearrange SproutModules to change the way your Sprout generates.

<img width="1231" alt="SproutStack" src="https://user-images.githubusercontent.com/52838585/179021393-102e1f4c-274d-4335-a7f5-d26f49de2dcb.png">

## Parameter List
On the left is a list of all the parameters that can be read and written to by this Sprout. You can add your own by clicking the "Plus" button on each header. Adding parameters to the "User" namespace allows you to have parameters exposed in a SproutActor's details panel.

<img width="273" alt="ParameterPalette" src="https://user-images.githubusercontent.com/52838585/179048181-1d074dd5-2a44-4063-9b1d-fba47a962716.png">

## Execution Stages
The Stack is separated into a few different Execution Stages. These can be filtered by clicking the corresponding buttons at the top of the stack to keep things from getting too cluttered.

*(NOTE: Forces are calculated during the **Branch Update** stage and are separated only for organization.)*

## Sprout Modules
Each execution stage is made up of modules. Some modules are **required**. You can change the class of module being used but you *can't* remove it. *(Notice that the Stem Spawner is a Required Module)*

In these modules you will see all of the parameters you can edit to control the way the Sprout generates. 

Each input may have a number of controls (from right to left):
* Reset to Default 
* Open DynamicInputMenu
* Create Edit Widget
* Log to Console

<img width="636" alt="InputControls" src="https://user-images.githubusercontent.com/52838585/179048476-2f2965ff-08b8-47ac-b29f-243e94bc3db0.png">

# Using the Sprout Mesh Builder

[<img width="697" alt="DemoLinkl_SMB" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/80020fb9-4837-4b45-a4a9-10b3fafedb54">](https://www.youtube.com/watch?v=chI6YiKrsT8&list=PLoSuAR9NLB2jICKdLULJKfKyCdZRC82_k&index=2)

This is where you will render leaf Textures and create leaf card Meshes. You can open the MeshBuilder by clicking the button in the MainToolbar or by creating a **SproutMeshBuilderAsset** in the ContentBrowser and double clicking it.

<img width="959" alt="SproutMeshBuilder" src="https://user-images.githubusercontent.com/52838585/179060757-ad8e8b66-c25f-4ee0-b238-67197e3573fb.png">

## Rendering Textures

Build complex mesh elements using SproutActors and render them to textures you can use in your materials.

<img width="959" alt="SMB_RenderTextures_annotated" src="https://user-images.githubusercontent.com/52838585/179063920-904cc33e-1790-4f10-a9e5-611043e8b1ae.png">

* In 🔴 *red* is the **Texture Preview** panel. Use this to analyze the textures that will be generated by the TextureCapture. These textures can be composited in the ALeafTextureCapture Blueprint.
* In 🔵 *blue* is the **Mode Toggle**. Quickly switch between **Sprout Edit** Mode and **Mesh Builder Edit** Mode to set up your scene.
* In 🟡 *yellow* are the **Render Tools**. Use these to position the **TextureCapture** Actor and create **Texture Assets**.

## Building Meshes

Build simple Leaf Mesh Cards and even more complex Mesh Groups that you can use directly in your Sprouts.

<img width="959" alt="SMB_BuildMeshes_annotated" src="https://user-images.githubusercontent.com/52838585/179074244-1913498b-74c3-4d05-885a-e8ffc5983a58.png">

* In 🔴 *red* is the **Scene Outliner** panel. Use this to manage your MeshBuilder asset. You can add new meshes and group copies of existing ones.
* In 🔵 *blue* are the **Builder Tools**. Use these to create and edit your mesh. You can Add vertices, split edges, add sockets, and more.
* In 🟡 *yellow* are the **Viewport Controls**. Use these to quickly manage your scene and selected elements without having to dive into the details panel. 

# Tips And Tricks