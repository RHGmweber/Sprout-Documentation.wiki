# USproutData
Holds all SproutNodes. Holds LOD graphs. Holds User Variables.
# ASprout
Actor representing Sprout in World. Holds all generated components. Uses a reference to a SproutData to regenerate. Can Edit variables exposed by SproutData.

Contains most functionality for generating a Sprout
# USproutNode
Used in SproutGraph to hold SproutStack info (modules and inputs) as well as generated data (FBranchNode, FTurtle, FLeafNode)
There are a few types
# USproutSplineComponent
Used to represent and edit an FBranchNode