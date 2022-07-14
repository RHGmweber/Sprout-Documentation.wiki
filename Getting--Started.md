# Quick Start
[<img width="697" alt="TestThumbnail" src="https://user-images.githubusercontent.com/52838585/161897566-f7cd37d6-fa29-4233-a95e-0f142d9704a0.png">](https://www.youtube.com/watch?v=X9Pow2Owr6I)

## Create A Sprout in Editor
To open the SproutEditor you can click the Sprout button on the main toolbar. This will create a new Sprout or Open an existing asset if one is selected in the content browser.

# Using the Sprout Graph
Every Sprout starts with a single stem node. Selecting this node lets you change its Modules in the SproutStack.

You can add branches and leaves to your Sprout by adding new nodes. Right click the graph background or drag off of an existing pin to bring up the node menu.

Drag off of a pin on the StemNode to add a child Branches to the stem. You can adjust the new BranchSproutNode's properties the same as the StemNode.
// Gif
SproutNode's can have multiple children. You can more child nodes using the same output pin as before.

In the GraphNode menu, there are some PresetNodes you can use to quickly build up your Sprout. Add the preset SNP_SmallBranches. 

// Gif

BranchSproutNodes and LeafSproutNodes can be turned into by right clicking and selecting the CreatePreset option.

// Gif

## Create A Sprout in Level
Sprouts spawned in level work the exact same way that they do in the standalone editor with the benefit of being able to interact with the world.
Sprouts can be dragged into the level from the ContentBrowser or placed from the PlaceActor menu
Sprouts that are not saved as an asset will be saved with the level they are in.

To edit your Sprout in level, switch to the EditMode 'SproutEdit'. This mode contains all the tools used to edit the Sprout in the Standalone Editor.

To edit the SproutGraph or SproutStack while in level, you can click the SproutButton on the toolbar. This will open an alternate version of the SproutEditor that does not include a viewport.

# Tips And Tricks