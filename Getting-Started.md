Basics
------

To interact with your robot, create an [`RobotConnection`][1] instance:

    from awconnection import RobotConnection

    robot_connection = RobotConnection()

Then connect it to the game using [`connect()`][2]:

    robot_connection.connect()

Issuing Commands
----------------

To issue a command to your robot, call the desired function on your [`RobotConnection`][1] instance. For example, to set the torque of your back to wheels to float `torque`, call:

    robot_connection.set_tire_torque("BackLeft", torque)
    robot_connection.set_tire_torque("BackRight", torque)

You can read more about this method on the [`RobotConnection`][1] page. Similarly, tire steering can be set using [`RobotConnection.set_tire_steering(tire_name, bearing)`][3]. The following block of code sets the steering of the front two wheels 20 degrees to the right:

    robot_connection.set_tire_steering("FrontLeft", 20)
    robot_connection.set_tire_steering("FrontRight", 20)

Again, you can read more about this method and others on the [`RobotConnection`][1] page.

[1]: https://github.com/griffinteller/AutonoWar/wiki/RobotConnection#class-robotconnection
[2]: https://github.com/griffinteller/AutonoWar/wiki/RobotConnection#connect
[3]: https://github.com/griffinteller/AutonoWar/wiki/RobotConnection#set_tire_steeringtire_name-torque

Getting Info
------------

Information about the robot's current state can be found using a `RobotConnection`'s `info` attribute. This is a `RobotInfo` instance that is updated behind the scene's to reflect the robot's current state. This instance contains references to different sensors, like `Altimeter` and `GPS`, in addition to certain miscellaneous values, like whether or not the robot `is_it`, or the `timestamp` that the sensor information was last updated. For example, this finds the current world position of the robot (independent of their orientation and starting location):

    world_position = robot_connection.info.gps.position

This value, in addition to other three-dimensional vectors and points, are stored in a class called Vector3. This class contains three attributes--x, y, and z--in addition to several utility methods. To read more, visit the corresponding pages:
+ `RobotInfo`
+ `Sensors`
+ `Vector3`