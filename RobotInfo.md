*class* `RobotInfo(info_dict)`
------------------------------
Class containing sensors and information about the robot. This class should never be instantiated by the user.

--------------
### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| altimeter | `Altimeter` | Measures distance above the ground.|
| gps | `GPS` | Evaluates world position. |
| gyroscope | `Gyroscope` | Evaluates orientation. |
| lidar | `LiDAR` | Creates matrix of distances corresponding to the robot's surroundings. |
| radar | `Radar` | Measures relative position of other robots in the game (orientation-independent). |
| timestamp | `long` | UTC-milliseconds (epoch time) that the last sensor update occured. |
| is_it | `bool` | Is the current robot it? Note: this will evaluate to false in singleplayer or non-tag multiplayer. |
| gamemode | `str` | Current gamemode. Can be one of `("Singleplayer", "Classic Tag", "Freeplay")`. I would recommend putting these in an enumeration of some sort, since these are subject to change.|
| map | `str` | Current map. Can be one `("Highlands", "Desert")`. I would recommend putting these in an enumeration of some sort, since these are subject to change.
| has_game_started | `bool` | Indicates whether a game is active. Returns false during the countdown to a game, and after it has finished. Returns true otherwise and in gamemodes without countdowns. |