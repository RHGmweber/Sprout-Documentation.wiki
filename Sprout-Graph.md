The Sprout Graph is where you will build up your asset using Sprout Nodes. These nodes hold the information branches and leaves need to spawn, update, and generate their meshes.

# Nodes
Selected Nodes will appear in the SproutStack where their modules can be edited.
MultiObject Editing is not supported in the SproutStack.

## Stem Node
Has no inputs, spawns stems and needs no parents.
## Branch Node
Holds spawned branches. Required to have a Branch Spawner, a MeshNodeSpawner, and a MeshGenerator. Has Branches Input. Has Branches Output and Split Branches Output.
## Leaf Node
Holds spawned leaves
## Split Node
Used to override generation of Split Branches. Has Split Branch Input and Branches Output, Split Output.
## Custom Node
Holds and generates branches that are saved or custom grown using the SproutSpline context menu.