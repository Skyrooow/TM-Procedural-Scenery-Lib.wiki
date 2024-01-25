# Intro
This tool is made of geometry node modifiers, if you are not used to it, you can read the [introduction page](https://docs.blender.org/manual/en/latest/modeling/modifiers/introduction.html) on blender.org.

It is meant to be used in complementary of the [Blendermania](https://github.com/skyslide22/blendermania-addon) addon. When I will talk about exportation, it refers to Blendermania export module.

## Quick links
- [Installation](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/wiki/1%E2%80%90Installation)
- [Guide (WIP)](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/wiki/2.0%E2%80%90Guide-(WIP))
- [Troubleshooting](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/wiki/5%E2%80%90Troubleshooting)
- [Workflow (old)](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/wiki/Workflow-(old))
- [Procedural road creation](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/wiki/3%E2%80%90Procedural-Road-Creation)

## Asset catalog
Assets are sorted in the catalog as following:
* TM Procedural Scenery
  * Demos
    * 4 demos of the geometry nodes in use
  * Landscape grids
    * Placeable grid generators
  * Materials
    * Decohill materials with the same render as in-game (alpha painting)
    * Road materials used in the demos
  * Modifiers
    * Landscape
      * TM_Disable_Influencer
      * TM_Generate_Grid
      * TM_Landscape_Flush_With_Route
      * TM_Procedural_Landscape
    * Road
      * TM_Road_From_Curve
    * Utils
      * TM_Show_Vertex_Alpha


# How to use the modifiers

## From the asset browser
To use all the modifiers from the library inside your blender project:
1. Open the asset browser.
2. Select the correct asset library in the top left drop-down list.
3. if you don’t see them, check if node trees are enabled in the filters (top right of the panel).
4. drag & drop any modifier on an existing object in the viewport. It will be added at the end of the modifier stack of the targeted object.

<p align="center">
  <img width="500" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/8ae5eba0-613b-4cdf-bec7-9addb5b907fa">
</p> 


## From the modifier panel
You can also add any modifier directly from the Modifiers panel of an object:
1. Select an object.
2. Open its Modifiers panel (in the Properties panel).
3. Click "Add Modifier".
4. Find "TM Procedural Scenery" -> "Modifiers".
5. Select a modifier and it will be added to the modifier stack of the object.

<p align="center">
  <img width="500" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/b2ca8bcb-483b-4576-b9a2-cf1ebe52592c">
</p> 



