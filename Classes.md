Top-level Classes
--------------

| Name | Info |
|------|------|
| `RobotConnection()` | Provides an interface between python and AutonoWar |
| `RobotInfo()` | Stores sensor information and other info about the robot's current state |
| `Vector3(x, y, z)` | Class storing a 3D vector |

Sensors
-------

| Name | Info |
|------|------|
| `Altimeter()` | Determines current elevation above the ground. |
| `GPS()` | Determines robot's current position. |
| `Gyroscope` | Determines robot's orientation. |
| `LiDAR()` | Determines robot's surroundings. This models the real life sensor that you can read more about elsewhere. |
| `Radar()` | Determines the *relative* location of other robots. |