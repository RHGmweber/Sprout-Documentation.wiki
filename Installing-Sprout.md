# To Install
Beta Testers can follow the provided link to download the pre-built version of the plugin.

Once Downloaded, navigate to the project where you'd like to install Sprout. **Create** a folder called **"Plugins"**

<p align="center">
<img width="350" alt="InstallInstructions" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/aee78256-2014-4a73-a99b-1995aa4fc5ae">
</p>

Now, **Paste** the unzipped **"SproutPlugin"** Folder into the created **"Plugins"** folder.

<p align="center">
<img width="350" alt="InstallInstructions_02" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/3a2b2490-bfde-4e16-a7d8-272eafa0a50e">
</p>
Now, when you open your project, Sprout should be installed and activated. You will be prompted to automatically update your UProject File to reflect these changes. 

-_Note that If the Engine was open when you pasted the plugin, you will need to restart before the plugin is enabled._

***

# Setting Up Sprout

There are some settings that can be changed in the Project Settings such as class defaults and visualizer options. You can edit these later when you are more familiar with Sprout.

## Depth Test with Stencil
The Sprout Mesh Builder makes use of the Depth Pass to render the _LeafMask_ and _BranchMask_. If you want to enable these features, you should enable **Depth Test With Stencil** in the Project Settings.

<p align="center">
<img width="900" alt="EnableStencilTest" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/e8155a6f-76db-4fcf-9469-b838d334241a">
</p>

<p align="center">
<img width="700" alt = "EnableStencil_Combined" src="https://github.com/RHGmweber/Sprout-Documentation/assets/52838585/6494bf02-94a7-4961-9c92-d793d06b3c88">
</p>

***

# Megascans Trees
Sprout is setup to work with the GlobalFoliageActor from the Megascans trees collections, which allow you to override wind and seasonal settings for all foliage across a scene. If you'd like to use these features, you'll need to import them from the Megascans library. 

You can then enable the material parameter _bUseGlobalFoliageSettings_ on any material instanced of the material **M_PivotPainterBase** in _'SproutPlugin/Materials/Base/M_PivotPainterBase'_.
