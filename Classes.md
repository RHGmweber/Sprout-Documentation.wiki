# Classes
## USproutData
Holds all SproutNodes. Holds LOD graphs. Holds User Variables.
## USproutInputScript
## ASprout
Actor representing Sprout in World. Holds all generated components. Uses a reference to a SproutData to regenerate. Can Edit variables exposed by SproutData.

Contains most functionality for generating a Sprout
## USproutNode
Holds SproutStack info (modules and inputs) as well as generated data (FBranchNode, FTurtle, FLeafNode). The SproutGraph allows users to add and edit new SproutNodes.

There are a few types which you can read about here: [SproutNodes](https://github.com/RHGmweber/Sprout-Documentation/wiki/Sprout-Graph#nodes).
## USproutSplineComponent
Used to represent and edit an FBranchNode. This component is the target for the Hand Editing tools.

# Interfaces
## ISproutScriptInputOwner