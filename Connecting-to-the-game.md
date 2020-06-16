Verifying our installation
--------------------------

To get started, create a python file. We'll call ours `robot.py`. To make sure our setup is working, let's add a print statement to our file:

![print("Hello World!")](https://i.ibb.co/FXsy88P/tut1.png)

While not required, it is highly recommended that you download an IDE like [PyCharm](https://www.jetbrains.com/pycharm/) to do your coding in. This will give you auto completion, coding tips, an environment to run your code in, and much more. If you do not want to use one, you can learn how to run python code from the terminal [here](https://pythonbasics.org/execute-python-scripts/).  
  
If you have set up your python environment correctly, you should see some output:

    Hello World!

Connecting to the Game
----------------------
Next, let's actually connect to our robot. After downloading the game, open it, build a robot, and start a singleplayer game with one controllable bot (the world does not matter right now). Once your robot is in a world, replace your file with the following lines:

    from awconnection import RobotConnection
    
    my_robot = RobotConnection()
    my_robot.connect()
    
    print(my_robot.info.altimeter.altitude)

If everything is set up correctly, running this while a game is active should print the robot's current height above the ground. Let's break this down line by line:

    from awconnection import RobotConnection
    
    my_robot = RobotConnection()

This gets the class `RobotConnection` from the package you installed earlier, and creates an instance of it. the `RobotConnection` class contains is how every command to the robot is issued, and how you collect information from your robot.

    my_robot.connect()

This starts some threads behind the scenes and attempts to connect to a running game. If no game is running, it will stall until there is one (ctrl-c on most terminals to cancel).

The altimeter and other sensors will be explained in a later tutorial.
 
