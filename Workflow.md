# Prerequisites
## Scene
The base setup requires 2 collections, one with the landscape and one with the route and other meshes that can be used to deform the landscape, I call them influencers.
All the meshes in the same collections as the route will be used to cut the landscape and create connection with it. So, you can create a mother collection, in which there will be a collection with meshes that will deform AND cut the landscape, and another collection only for meshes used to deform the landscape:

<div display="flex" align-items="center" justify-content="space-around"
  <img max-width="100%" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/4849e223-692b-4fdc-885e-f0fa8fe1d419">
  <img max-width="100%" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/4ada8260-71c1-4c67-981d-c0123918fe48">
</div>

## Route
The route can be imported from Trackmania via common method (ninja ripper), or it can be created in blender (i.e using TM_Road_From_Curve modifier).
Ensure your route is perfectly cleaned, there should be only the surface, no micro faces left on the borders (if there are some, you'll be able to spot them by looking at the way the landscape is deformed)