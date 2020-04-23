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