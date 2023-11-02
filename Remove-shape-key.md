
## The usage of shape key
Shape key is used to store the trajectory data for animation. Each frame is stored in a sheep key.

## Why to remove the shape key?
Since Blender 4.0, users can add custom modifiers created by the geometry node. This brings great power to the user to manuplicate the geometry. Thus, such modifier is forested to be used more and more. However, In Blender, one can not apply a modifier to a geometry with a shape key, raising the problem that we must choose either `Modifier` or `Shape key`. On another hand, the animation feature can also be implemented using the geometry node. So, we decide to drop the shape key, and use the geometry node.

The drawback of this change:
- one can not edit the frame directly.

## Technical detail
Shape key is used in the `base/object.py`.