* [Modules](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#modules)
* [Execution Stages](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#execution-groups)
* [Parameter Palette](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#parameter-palette)

# Overview
This is how you make Sprouts cool. Link simulation data between modules for interesting new effects!
# Modules
Modules call an Execute function that can read/write to the simulated Sprout Elements. (_see_ [BasicSproutTypes](https://github.com/RHGmweber/Sprout-Documentation/wiki/FSproutTypes)). 

Modules can also write to **Output Variables** that can be used in later modules of the same _Execution Stage_

# Execution Stages
<img width="1024" alt="Stages" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/c3695932-4e12-4231-8b24-e591cd491506">

Execution stages are basically groups of modules that are processed in order. 
* Note: Any output variables that are written to in a module are only available within the same stage.
#### Branch Spawn
Spawn and initialize new _Branch Nodes_.
#### Branch Update
Simulate active _Turtles_. The **_BranchGrower_** will Calculate the **Forces** that will be applied and the _Turtle's_ transform will be updated.
#### Forces
All of the forces that will affect a branch's simulation. The modules here contribute to the Force Sum on a simulated Turtle. This is calculated by the _BranchGrower_ module. The **Forces** collection is not _exactly_ an execution stage. It is separated for convenience. 
#### Events
Process any events that have been sent during the **_Branch Update_** Stage.
#### Leaf Spawn
Spawn _Leaf Nodes_ from created _Branches_.
#### Mesh Spawn
Spawn _MeshNodes_ for each _BranchNode_ in the Sprout. This is performed after Simulation has finished.
* Note: There are a few exceptions to this, such as with the SpawnFromTrunk BranchSpawner (see [MeshDependency]).
#### Mesh Generation
Generates a mesh for each MeshNode spawned during **_Mesh Spawn_**.
#### Mesh Update
Modules that edit the Mesh spawned during **_Mesh Generation_**.
#### Leaf Mesh Spawn and Edit
This works similarly to standard Mesh Spawning with the exception that we do not use _MeshNodes_.
# Parameter Palette
The parameters/attributes listed here allow you to Read and Write to the data on Sprout Elements by **drag-dropping** them into the stack. 
* You can add custom variables by clicking the plus button next to a category.
* **_Note_**: You can access parent parameters by holding _Alt_ and then _dragging_. _(This will be changed in future versions.)_ 

The categories are :