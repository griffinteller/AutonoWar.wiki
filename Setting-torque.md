Setting Torque
--------------

To make your robot move, you must set a torque for its tires. After creating a RobotConnection instance, lets call it `my_robot`, call `set_tire_torque` on it:

    from awconnection import RobotConnection
    
    my_robot = RobotConnection()
    my_robot.connect()

    my_robot.set_tire_torque("BackLeft", 500)

The `set_tire_torque` command takes two arguments, the `tire_name` and the `torque`. While I tend to just fiddle with the torques until it works right, you can actually calculate what you need:

+ Tires weigh 20 Kg
+ Blocks weigh 100 Kg
+ Tires are ~1.1 m in diameter
+ Torque is in Newton-meters

Again, understanding the physics of this and calculating exactly what torque is necessary is not required. But it might be fun :)  
  
You may find it cumbersome to set every tire's torque individually every time. A utility function can be helpful:

    def set_all_tire_torques(torque):
    
        my_robot.set_tire_torque("BackLeft", torque)
        my_robot.set_tire_torque("BackRight", torque)
        ...
    

