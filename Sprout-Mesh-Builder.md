This editor allows you to create leaf card meshes to use while building your Sprouts by editing a **SproutMeshBuilderAsset**.
MeshBuilderAssets store important information about the editor scene AND they can be used as a MeshSource when building Sprouts.

In the Editor you can:
* Create and Edit new Mesh Cards using the **MeshBuilder**.
* Render out Textures or use existing Texture Atlases.
* Use the SceneOutliner to create and organize meshes, groups of meshes and LODs.
* This Editor has its own **MeshBuilder** EditMode. To easily edit Sprouts in the scene, use **ToggleEditMode** in the toolbar to switch to the **SproutEdit** Mode.

[<img width="638" alt="TestThumbnail_2" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/0507a96d-1c09-4a05-ad48-82a9df9a25ad">](https://www.youtube.com/watch?v=A4CUEIoA7iw)

# Overview
* [Commands](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Mesh-Builder#Commands)
* [Types](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Mesh-Builder#types)
* Viewport
* Toolbar
* [Scene Outliner](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Mesh-Builder#SceneOutliner)
* [DetailsPanel](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Mesh-Builder#DetailsPanel)

# Commands
#### Mesh Editing
* **Isolate MeshBuilder** (_H_) - Hide all objects in the scene that are not Mesh Builders. Useful for clearing space while editing meshes.
* **Show Widget** (_Ctrl+W_)    - Show/Hide the edit widget.
* **Draw Through** (_Z_)        - Draw _Vertices _and _Edges _through meshes.
* **Show Normals** (_N_)        - Show/Hide mesh Normals.
* **Show Pivot** (_P_)          - Show/Hide the _Pivot _for the Edited Mesh
* **Snap Pivot** (_Shift+P_)    - Snap the _Pivot_ to the current selection.
* **Select All Elements** (_A_) - Select all Edges, Vertices, Sockets, and UVs for the edited Mesh.
* **Select All Element of Type** (_Ctrl+A_) - Select all mesh elements of the same type as the current selection. (ie. If a _Socket_ is selected, all Sockets will be selected)
* **Delete Selected** (_Del_)   -  Delete the current selection. This will delete actors or mesh elements.
* **Cycle Tools** (_Number Keys (not Numpad)_)  - Cycle through the basic SproutMeshBuilder tools. (These can be seen in the _Editing_ section of the **Mode Toolbar**).
* **Box Select** (_Ctrl+Alt+Drag_) - Box select mesh elements. Some tools (like the _AddSocket_ tool) may block this from working.
* **Select Shortest Path** (_Alt+Click Edge_) - Select the edges on the shortest path between two edges. Hold _Shift_ to add to the current selection.
#### Scene Management
* **New Mesh** (_Ctrl+N_)       - Create a new _SproutMeshElement_ on the selected _MeshBuilder_.
* **Group** (_Ctrl+G_)          - Group the selected _SproutMeshElements_.
* **Ungroup** (_Ctrl+Shift+G_)  - Ungroup the selected _SproutMeshElements_.

# Types
#### SproutMeshBuilder
The actor responsible for managing created meshes. This actor's _Frame_ represents the bounds for AutoUV calculations. The _BackingPlane_ displays the current material that will be applied to any child meshes. 
#### TextureCapture
The actor responsible for configuring the Textures to capture and for rendering the images.
#### SproutMeshElement
The Mesh actors themselves. These actors hold the created mesh data.

By default, these are **_Linked_** when duplicated. **_Linked_**  meshes are updated when their source mesh is changed. 
* Note: Currently, only _Linked_ MeshElements can be used to build clusters.
#### SproutGroupActor
Actors used to build clusters of **SproutMeshElements**. They also allow for the creation of LODs for your cluster. 
#### SproutLODGroup
Works similar to a group.  All of the child _SproutMeshElements_ will be merged to create the LOD.
# Viewport
### Tools
Needs its own page

# SceneOutliner
Manage the actors in the scene. 
Some items have associated actions:
* **MeshBuilder** actors have a button to add new MeshElements.
* **SproutGroupActors** actors have a button to add new LODGroups.
* _Linked_ MeshElements can be drag-dropped in the Outliner to change which cluster they belong to. Dragging a **MeshElement** into an empty space in the outliner (or onto the **World** item) will create a new _**GroupActor**_.
# DetailsPanel
The details panel is mainly used for editing the SproutTextureCapture Actor.
### Mesh Builder 
* Set a backing material on the MeshBuilder.
### Texture Capture
* Used to configure the SproutTextureCapture Actor.
* This is where the _Output Textures_ are setup.