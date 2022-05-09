# FBranchNode
Holds all spawned and simulated data. Has an ID used to get it from SproutData
# FTurtle
Turtles are used to simulate the branch. They are created in Branch Spawn and "walked" in Branch Update. 
# FLeafNode
Spawned during Leaf Spawn. Holds Transform info about leaves and any other info provided by user (ie. Color, Health, etc)
# FMeshNode
Has a RawMesh. Can spawn multiple per branch.