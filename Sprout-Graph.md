The Sprout Graph is where you will build up your asset using Sprout Nodes. These nodes hold the information branches and leaves need to spawn, update, and generate their meshes.

# Commands
* **Solo Node** ( _S_ ) - Hide all but the selected node. Using "Solo" again will solo the node's hierarchy. Using "Solo" with nothing selected will clear any soloing.
* **Invert Selection** ( _Ctrl+I_ ) - Select all of the nodes that aren't currently selected.
* **Select Heirarchy** ( _H_ ) - Select this node and its parents until the stem node is reached.
* **Zoom To Selection** (_F_) - Focus the graph on the current select nodes.
* **Create Comment** (_C_) - Create a comment node. If there are selected nodes, they will be surrounded by the comment.
* **Arrangement** () - All of the traditional organization commands from the blueprint graph are available in the Sprout Graph.

# Nodes
Selected Nodes will appear in the SproutStack where their modules can be edited.
* _Note:_ MultiObject Editing is not yet supported in the SproutStack.

## Stem Node
Has no inputs, spawns stems and needs no parents.
## Branch Node
Holds spawned branches. Required to have a Branch Spawner, a MeshNodeSpawner, and a MeshGenerator. Has Branches Input. Has Branches Output and Split Branches Output.
## Leaf Node
Holds spawned leaves
## Custom Node
Holds and generates branches that are saved or custom grown using the SproutSpline context menu.

# Modifier Nodes
These nodes are used only to change the mesh generation of existing nodes.
## Stitch Node
Used to blend the transition between a parent and child branch when the child should "continue" the parent. 

This is useful when spawning from a *Photogrammetry Trunk Mesh** or for **Split Children**
## Split Node
Override the mesh generation of a branch that is split. 
This node will generate a mesh for a **Split Parent** that blends into the correct number of open loops to support a Stitch with any **Split Children**
## Weld Node
Spawns a MeshNode and to help blend a child branch with its parent.

This node should be connected to the **Child SproutNode's** _Branches_ pin.
