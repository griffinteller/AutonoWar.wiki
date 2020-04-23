Welcome to the AutonoWar wiki!

Quick Start
-----------

To get up and running quickly, [install both AutonoWar and AW Connection](https://github.com/griffinteller/AutonoWar#installation), start a game, and then create a python file starting with
    
    from awconnection import RobotConnection
    
    robot_connection = RobotConnection()
    robot_connection.connect()

This will start the necessary threads to connect your file to the game instance. When all of your user logic is done, call

    robot_connection.disconnect()

to stop all threads except the main one. To learn about how to make your robot take its first steps (rolls), check out the [Getting Started](https://github.com/griffinteller/AutonoWar/wiki/Getting-Started) page.