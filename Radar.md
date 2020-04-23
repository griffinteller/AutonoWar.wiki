*class* `Radar()`
-----------------
Sensor determining the locations of other robots.

-----------
### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| pings | `list` of `Vector3` | List of opponent locations in *relative, orientation-independent space*. To find the world location of the ping, add this ping vector to your world location. |
| it_ping | `Vector3` | Ping of "it" in classic tag. Evaluates to the zero vector if the robot is not playing classic tag. |