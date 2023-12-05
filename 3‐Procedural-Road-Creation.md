# Setup
Creating roads with TM_Road_From_Curve modifier allows you to edit the curve whenever you want. You can use a Bezier curve or a Nurbs curve depending on your preferences, but if you use a Bezier curve, you won’t be able to use the Round angles feature.
1. Add a curve object that will be the source curve.
2. Add a mesh object, on which you’ll add the TM_Road_From_Curve modifier.
3. Setup materials and settings from the modifier.
4. Edit the curve as you want, cyclic is allowed.

The resulting object can be exported at anytime if you list all materials used by the modifier in its material list (the path material and the border material).

# Road tilt
First you should set the “Twist Method” to Z-Up in the curve Shape properties.

Then you can edit curve tilt for each control point by opening the top right “Item” panel (press N).

# Path bending:
You can bend the generated road using the “Radius” value of control points:
1. Open the top right panel and select a control point in the curve.
2. Set a value between 0 and 2.
   - < 1 concave road
   - 1   flat road
   - \> 1 convex road (bump)

Don’t go over 2, it would raise the bending propagation.
