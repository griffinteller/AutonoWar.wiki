*class* `Gyroscope()`
--------------------
Sensor determining the orientation of the robot. This class's three vector attributes—`forward`, `up`, and `right`—represent the robot's normalized local vectors in world coordinates. For example, if the robot was facing due north and straight upwards, `forward` would equal `[0, 0, 1]`, `up` would equal `[0, 1, 0]`, and `right` would equal `[1, 0, 0]`. Euler angles and quaternions (possibly) coming soon.

-------------------
### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| forward | `Vector3`| The robot's normalized forward vector. |
| up | `Vector3` | The robot's normalized upwards vector. |
| right | `Vector3` | The robot's normalized rightwards vector. |
| is_upside_down | `bool` | Whether or not the robot is physically upside down, independent of user coordinate flipping. |