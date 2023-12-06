This is the workflow explained for version 1.1.0. For 1.2.0, Guide is a work in progress.

# Step 0: Prerequisites

## Scene
The base setup requires 2 collections, one with the landscape and one with the route and other meshes that can be used to deform the landscape, I call them *influencers*.
All the meshes in the same collections as the route will be used to cut the landscape and create connection with it. So, you can create a mother collection, in which there will be a collection with meshes that will deform AND cut the landscape, and another collection only for meshes used to deform the landscape:

RM_Circle and RM_Route will deform and cut the landscape. | RM_Circle and RM_Route will deform the landscape but only RM_Route will cut it
:---:|:---:
![](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/bea516bf-7135-48ee-be92-26a3a6f60677) | ![](https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/40e76e0b-b2df-441a-b027-13ce2c6f9cbd)

**N.B. All *influencers* must be one-sided non-manifold geometry, like a plane, a circle or a block surface.**

## Route
The route can be imported from Trackmania via common method (ninja ripper), or it can be created in blender (i.e using TM_Road_From_Curve modifier).
Ensure your route is perfectly cleaned, there should be only the surface, no micro faces left on the borders (if there are some, you'll be able to spot them by looking at the way the landscape is deformed)
<br />
<br />


# Step 1: add a grid
**If you have already an existing landscape, skip this step.**
1. Open the asset catalog, and under “landscape grids” you’ll find different grid generators, their named size corresponds to TM blocs.
You can drag & drop one of your choices in your scene.
2. To move it at the world origin you can press “shift+s -> selection to cursor” (ensure your 3d cursor is at the world origin).
3. Now you can open the modifier panel of the placed grid, and edit the settings. You can extend the Size X & Size Y and it will stay centered at the Center location.

### Details:
- The Tile Size (8.0) should not need to be changed but it is available.
- You can enable Triangulate to converts quads to tris on each diagonal. It can make the landscape look better, but I don't recommend enabling it, it will make the landscape size (weight) bigger.
- UVs correct aspect should always be enabled, unless you have a non-square grid and want to stretches the UVs to have a square ratio.

### Can I sculpt or edit this grid by hand?
Yes, to do so, you first need to apply the modifier of the grid (top right of the modifier panel drop down menu).
Try to keep the grid topology, so deform the landscape only on the Z axis, and don't dissolve or delete vertices at this step.
<br />
<br />


# Step 2: Create the landscape
**If you have already sculpted / modeled your landscape, you can follow the same steps, but don't select a generation preset (leave it 0) and ignore related settings. You'll only need to enable landscape influence and distant LODs.**

## Add the modifier
On the previously created grid (or on the existing landscape), you can add TM_Procedural_Landscape modifier by drag & drop from the asset library (It should then be below the grid generator modifier, if existing).

## Setup landscape influence
- All the meshes in the Collection input will be used to deform the landscape
- Flat range is the range within the landscape will try to be on the same plan than the closest influencer.
- Falloff range is the range within the influence will fade to 0 (starting after flat range).

If your route is not correctly cleaned, you’ll see that the landscape doesn’t align correctly with the route tilt.

## Landscape generation
Now you can select a landscape generation preset and edit the next settings:
   - Transform landscape:
     - Weight: Can be used to set the landscape generation factor (0 = no generation). Can be weight painted if the original grid is real and you link this attribute to a vertex group.
     - Delta height: The Z range of the landscape.
     - Smooth: A smooth factor to make the landscape smoother.
     - MidLevel: This offsets the Z zero point for the generation, when this value is changed, landscape part that goes above or below height range will be clamped.
     - UV Scale: Scale the landscape generation, higher values will result in more density.
     - U Offset (X): Move the landscape generation on the X axis.
     - V Offset (Y): Move the landscape generation on the Y axis.
     - UV Rotation: Rotates the landscape generation.

   - Additive filters:
     - These filters allow making quick desired shape to the landscape. They are additive so you can make ratios i.e., Line Y 1:2 Line X.
     - Exponent: The filter value is raised to this exponent. The higher the exponent is above 1, the closer to 0 the landscape will be, and the lower the exponent is below 1, the closer to 1 the landscape will be.

## Materials & LODs
   - Altitude based materials (not necessarily - you can set materials manually if you have a real landscape):
     - Allow selecting 3 different materials that will be assigned to the landscape depending on the Z position of faces. Starting from the lowest altitude, “Material N Altitude” value determine the lowest point for the N material.
     - Don’t let one input empty, if you need only 1 or 2 materials, you can set it on multiple inputs.

   - Distant LODs:
     - This is used to decimate the landscape the further from Landscape influence it is. Resulting in a great reduction of the polygons amount. There are 3 Levels of Detail, plus the level 0 that isn’t altered.
     - LOD N Start: The distance between the previous LOD and the current one.
     - LOD N: The detail attenuation base, higher value means less detail.

## Optional
You can apply the modifier to make the changes real (previous modifiers must be applied before). If you want to edit the landscape manually, it is mandatory.
<br />
<br />


# Step 3: Connect the landscape with the route
On the previously generated landscape (or on your custom landscape), you can now add TM_Landscape_Flush_With_Route modifier by drag & drop from the asset library (It should go below the previous modifiers in the modifiers panel).
- First you can setup Route collection input.
- Now toggle Enable and the landscapes is modified to flush with the route, it is quite fast compare to other methods, so if you have a good cpu (I believe Intel 11th gen +) you’ll be able to edit the route in real time with a decent amount of fps.
- Toggle Show only borders or Wireframe view to have a different visibility if needed.

You can also apply the modifier to make the changes real (previous modifiers must be applied before) and go on editing your landscape.
<br />
<br />


# Exporting:
- You can export the landscape without applying the modifiers. To do that, you’ll need to list all used materials in the material list panel of the object. So, if you have 3 different Altitude based materials, you must add them all (index 0 should be material 0, index 1 is material 1 and index 2 is material 2). If you have the same material in multiple input of the modifiers, you only need to add it once in the material list.
- If you want to make the landscape real and go on with manual editing, instead of applying each modifier, you can just convert the object to mesh so you’ll be able to keep the original:
  1. Select one or multiple object(s)
  2. Right-click -> Convert To -> Mesh
  3. In the drop-down menu at the bottom left, check “Keep Original”
  4. Hide the originals objects


