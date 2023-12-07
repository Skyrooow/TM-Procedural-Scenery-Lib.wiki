# Setup
Creating roads with TM_Road_From_Curve modifier allows you to edit the curve whenever you want. You can use a Bezier curve or a Nurbs curve depending on your preferences, but if you use a Bezier curve, you won’t be able to use the Round angles feature.
1. Add a curve object that will be the source curve.
2. Add a mesh object, on which you’ll add the TM_Road_From_Curve modifier.
3. Setup materials and settings from the modifier.
4. Edit the curve as you want, cyclic is allowed.

<p align="center">
  <img width="1000" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/cd8a1339-eab1-496f-a200-ca3c45c7ed1b">
</p>


# Curve editing
## Road tilt
1. Set the “Twist Method” to Z-Up in the curve Shape properties.
2. Edit curve tilt for each control point by opening the top right “Item” panel (press N).

## Path bending
You can bend the generated road using the “Radius” value of control points:
1. Open the top right panel and select a control point in the curve.
2. Set a value between 0 and 2.
   - < 1 concave road
   - 1   flat road
   - \> 1 convex road (bump)

Don’t go over 2, it would raise the bending propagation along the control poiints.

<p align="center">
  <img width="1000" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/0a299d37-ecbb-4fe1-bc4e-d058505e038e">
</p>

# Modifier panel
- Settings:
  - Select the source curve and choose the materials for the road.
  - Enable/disable Low Poly for better performances during editing.
  - Borders Alpha blend makes the borders fade from 1 to 0, going from UV to Py texture projection (for Decohill materials).
- Round angles:
  - Enable/disable rounding the curve at each control points.
  - Interpolate Tilt and Radius: interpolate the tilt and the radius inside the rounded turns.
  - Max round radius: the greatest radius the curve will round to. Small turns use automatically a smaller radius.
- Path bending:
  - Enable/disable the feature.
  - Path bending factor: 1:1 scale factor for the path bending (If this factor is 4.0, then the bend max amplitude is 4.0).
- Path / Borders properties:
  - Allow changing the road size and resolution (subddivisions).
- Path / Borders UVs:
  - Allow editing the road UV projection.

# Export
The resulting object can be exported at anytime if you list all materials used by the modifier in its material list (the path material and the border material).
<p align="center">
  <img width="500" height="auto" src="https://github.com/Skyrooow/TM-Procedural-Scenery-Lib/assets/151015957/a895b78f-eb03-44aa-8d84-fd6961c774e4">
</p>