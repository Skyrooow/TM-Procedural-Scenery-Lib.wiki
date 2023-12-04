# Prerequisites
## Scene
The base setup requires 2 collections, one with the landscape and one with the route and other meshes that can be used to deform the landscape, I call them influencers.
All the meshes in the same collections as the route will be used to cut the landscape and create connection with it. So, you can create a mother collection, in which there will be a collection with meshes that will deform AND cut the landscape, and another collection only for meshes used to deform the landscape:

<div style="width: 80%;">
  <figure style="display: inline-block; text-align: center; margin: 0;">
    <img style="max-width: 100%; height: auto;" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/bea516bf-7135-48ee-be92-26a3a6f60677">
    <figcaption>RM_Circle and RM_Route will deform and cut the landscape.</figcaption>
  </figure>

  <figure style="display: inline-block; text-align: center; margin: 0;">
    <img style="max-width: 100%; height: auto;" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/40e76e0b-b2df-441a-b027-13ce2c6f9cbd">
    <figcaption>RM_Circle and RM_Route will deform the landscape but only RM_Route will cut it.</figcaption>
  </figure>
</div>

## Route
The route can be imported from Trackmania via common method (ninja ripper), or it can be created in blender (i.e using TM_Road_From_Curve modifier).
Ensure your route is perfectly cleaned, there should be only the surface, no micro faces left on the borders (if there are some, you'll be able to spot them by looking at the way the landscape is deformed)

