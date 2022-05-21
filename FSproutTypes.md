# FBranchNode
Holds all spawned and simulated data. Has an Id that is used to reference the branch in code and Blueprints.

FSplineCurves - represent the branch as it is being walked. Filled after each iteration by child Turtles.

TArray\<FMeshNode\> - All meshes spawned for this branch. Filled by UMeshNodeSpawner.
# FTurtle
Turtles are used to simulate branch growth. They are created in Branch Spawn and are "walked" in Branch Update. Every simulation iteration, their current info is stored in a FBranchNode
# FLeafNode
Spawned during Leaf Spawn. Holds Transform info about leaves and any other info provided by user (ie. Color, Health, etc)
# FMeshNode
Has a RawMesh. Can spawn multiple per branch.