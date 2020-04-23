*class* `LiDAR()`
-----------------
Class determining the distance to obstacles in the world in the form of a spherical matrix of distances.

---------------------
### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| distance_matrix | `list` of `list` of `float` | 12x72 matrix of distances. This represents a 360 degree horizontal FOV, and 60 degree vertical FOV, from 30 degrees below the robot to 30 degrees above. Both are currently at 5 degree resolution, with [0, 0] being straight ahead and 30 degrees above the robot, and [11, 71] being 355 degrees around the robot and 30 degrees under it. Important note: everything is normal to the robot. If your robot is banked sideways, you will get a sideways view of the world. The only caveat is `flip_coordinates()`—if you call `flip_coordinates()`, left becomes right and up becomes down, just like everything else.