*class* `RobotConnection()`
---------------------------
Class allowing an interface between python and AutonoWar. You should only have one instantiated at any time, and `connect()` *must* be called on your object for the connection to initialize. When your logic is finished, call `disconnect()` to end the connection threads.

### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| info |`RobotInfo`| Contains information about the current state of the robot. To read more, visit the `RobotInfo` class page.
### Method Summary
| Method | Parameters | Return Type | Description |
|--------|------------|-------------|-------------|
| flip_coordinates | None | None | Rotates the internal coordinate system of the robot 180 degrees around the forward axis. This can be helpful if your robot flips over and you want to continue driving with old code. This reverses steering, torque, and lidar. |
