Steering
--------
Similar to setting torque, you can control the angle of the robot's wheels using `set_tire_steering`:

    my_robot.set_tire_steering("BackLeft", 20)

This makes the back-left tire (or whichever tire you named that) point 20 degrees to the right. All steering is **clockwise off of vertical**, so 0 means straight, 90 means all the way to the right, and -90 means all the way to the left.

Steering Modes
--------------
You may find it helpful to do different kinds of steering in different situations. If you want to continue moving forward while also steering, like a car, simply angle the front wheels:

    my_robot.set_tire_steering("FrontLeft", 20)
    my_robot.set_tire_steering("FrontRight", 20)

    """
    Which produces the following result:
   
    -------->
    /------/
    |      |
    |      |
    |------|

    """

You may also want to steer in place. Simply setting the torques on opposite sides to opposite values won't produce reliable results, but you can help it by creating a "cirle" of wheels:

    my_robot.set_tire_steering("FrontLeft", 20)
    my_robot.set_tire_steering("FrontRight", -20)
    my_robot.set_tire_steering("BackLeft", -20)
    my_robot.set_tire_steering("BackRight", 20)

    my_robot.set_tire_torque("FrontLeft", -500)
    my_robot.set_tire_torque("FrontRight", -500)
    my_robot.set_tire_torque("BackLeft", -500)
    my_robot.set_tire_torque("BackRight", -500)


    """
    Which produces the following result:
   
    ------->
    /------\
    |      |
    |      |
    \------/
    <--------

    """