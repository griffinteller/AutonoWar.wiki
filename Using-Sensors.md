Using Sensors
-------------
Information about the robot's current state can be retrieved through `my_robot.info`. Each of its attributes, called `Sensor`s, hold data relating to the robot's state. For example to retrieve the robot's altitude off the ground,

    >>> print(my_robot.info.altimeter.altitude)
    15.8

That would indicate your robot was ~16 meters off the ground. Here, we access the `Altimeter` sensor connected to our robot, called `altimeter`, and print the attribute `altitude`, corresponding with distance off the ground.

Let's look at another example:

    >>> print(my_robot.info.gps.position)
    <Vector3 Object>

Vector3
-------
Many pieces of data relating to your robot, like its position, are stored as three dimensional vectors:

    [x_coordinate, y_coordinate, z_coordinate]

In general, x is right, y is up, and z is forward. Together, three values make some sort of position or arrow in space. Internally, these are stored as a `Vector3` object, which have three attributes, `x`, `y`, and `z`. 

    >>> print(my_robot.info.gps.position.x)
    -200.3

That would mean your robot is 200.3 meters to the left of the center of the map.

Other Sensors
-------------
You can find all of the sensors on the `RobotInfo` page, and all of the details about each sensor on the corresponding page.

