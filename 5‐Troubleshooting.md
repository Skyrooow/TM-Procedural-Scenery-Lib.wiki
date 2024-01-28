# Understand the route compatibility

The algorythm used to generate the landscape around the route involves some limitations, not every type of route can connect with the landscape. So I made an accessible way to see and understand the route compatibility.

<p align="center">
  <img width="1000" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/1fc8747f-4c74-4836-b19a-b4389db4ffd6">
</p> 

**Anything that is not white will not be connected to the landscape, but this does not always mean an issue. It can be done manually after the modifiers are applied, when the landscape can be edited in edit mode.**

Notes : 
- These colors can be displayed only in material preview or rendered viewport mode.
- `Max slope` also modify the way the landscape is influenced, it should not be set much higher than the default value (55°), higher value will make really steep landscape peak, and it cannot go above ~ 80°.
- There is a clearance area around an incompatibility detection, so for instance, inside a red area, not all the mesh faces are the cause, but it should likely be centered to the area (Depending the faces size it might not look centered).

***

# Find mesh issue(s)

<p align="center">
  <img width="1000" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/bece0ad4-1bca-46ad-acb2-a815a3c1c836">
</p> 

Notes :
- Holes inside the route are allowed, as long as they are not very very tiny (< 0.5).
- if a section of the route is missing from this view, it's because it is not compatible to join with the landscape. If you think it should be, then it means that this section has a mesh issue like an unwanted vertical face or it overlaps itself somehow.

