# FBranchNode
Holds all spawned and simulated data. Has an Id that is used to reference the branch in code and Blueprints.

FSplineCurves - represent the branch as it is being walked. Filled after each iteration by child Turtles.

TArray\<FMeshNode\> - All meshes spawned for this branch. Filled by UMeshNodeSpawner.
# FTurtle
Turtles are used to simulate branch growth. They are created in Branch Spawn and are "walked" during Branch Update. Every simulation iteration, their current info is stored in an FBranchNode.
# FLeafNode
Spawned during Leaf Spawn. Holds Transform info about leaves and any other variables/attributes provided by the user (ie. Color, Health, etc)
# FMeshNode
Spawned during the MeshSpawn Stage. Mesh information generated during the MeshGeneration Stage is stored here. Variables can also be added to MeshNodes. Users can spawn multiple MeshNodes per branch.