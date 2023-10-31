* [Modules](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#modules)
* [Execution Stages](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#execution-groups)
* [Parameter Palette](https://github.com/RHGmweber/DocsTest/wiki/Sprout-Stack#parameter-palette)

# Overview
This is how you make Sprouts cool. Link simulation data between modules for interesting new effects!
# Modules
Modules call an Execute function that can read/write to the simulated Sprout Elements. (_see_ [BasicSproutTypes](https://github.com/RHGmweber/Sprout-Documentation/wiki/FSproutTypes)). 

Modules can also write to **Output Variables** that can be used in later modules of the same _Execution Stage_
# Execution Stages
Execution stages are basically groups of modules. Any output variables that are written to in a stage are available within the same stage. There are a few stages. These are detailed elsewhere.
# Parameter Palette
The parameters listed here are a standard set of variables that can be used and set by dragging and dropping them into the stack. You can add custom variables by clicking the pluses. You can access parent parameters by alt dragging. The categories are :