*class* `RobotConnection()`
---------------------------
Class allowing an interface between python and AutonoWar. You should only have one instantiated at any time, and `connect()` *must* be called on your object for the connection to initialize. When your logic is finished, call `disconnect()` to end the connection threads.

-----------
### Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| info |`RobotInfo`| Contains information about the current state of the robot. To read more, visit the `RobotInfo` class page.

-------------
### Instance Method Summary  
### connect()  
Initializes connection to AutonoWar. 

##### Returns  
`None`  

### disconnect() 
Ends connection to AutonoWar

##### Returns  
`None`  
  
### flip_coordinates()  
Rotates the internal coordinate system of the robot 180 degrees around the forward axis. This can be helpful if your robot flips over and you want to continue driving with old code. This reverses steering, torque, and lidar.

##### Returns  
`None`  
  
### set_tire_torque(tire_name, torque)
Sets tire `tire_name`'s torque to `torque`, where `torque` is in N*m.

##### Parameters  
+ tire_name : `{"BackLeft", "BackRight", "FrontLeft", "FrontRight}`
  + The tire on which to apply the torque.
+ torque : `float`
  + The torque, in Newton-meters, to apply to the tire. For reference, the default robot weighs 1580 Kg, which corresponds with ~15,480 N of downwards force.

##### Returns  
`None`  
  
### set_tire_steering(tire_name, bearing)
Sets the steering of tire `tire_name` to `bearing`.  

##### Parameters  
+ tire_name : `str`
  + The tire on which to apply the torque
+ bearing : `float`
  + Bearing, in degrees clockwise off of vertical

##### Returns  
`None`

### lock_info()
Freezes `info` updates until `unlock_info()` is called.

##### Returns  
`None`

### unlock_info()
Resynchronizes `info` with the game.

##### Returns  
`None`


