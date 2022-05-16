# FBranchNode
Holds all spawned and simulated data. Has an Id that is used to reference the branch in code and Blueprints.

FSplineCurves - represent the branch as it is being walked. Filled after each iteration by child Turtles.

TArray\<FMeshNode\> - All meshes spawned for this branch. Filled by UMeshNodeSpawner.
# FTurtle
Turtles are used to simulate the branch. They are created in Branch Spawn and "walked" in Branch Update. 
# FLeafNode
Spawned during Leaf Spawn. Holds Transform info about leaves and any other info provided by user (ie. Color, Health, etc)
# FMeshNode
Has a RawMesh. Can spawn multiple per branch.