**Library of Functions made available by the Robot Module**

The module uses python as its language, so it is expected that you in-turn use python while using this module :)

* 1. Introduction
* 2. Getting Started
* 3. Using the Grid World
* 4. Obstacles on the Grid
* 5. Controlling the Motors
* 6. Free Roam
* 7. Pathfinding
* 8. Working with the Nodes
* 9. Resetting the Robot
* 10. Using the LEDs
* 11. Using the Infrared (IR) Sensor
* 12. Using the Ultrasonic (US) Sensor
* 13. Using the Camera


| Operation        | Result           | Arguments  |
| ------------- |:-------------:| -----:|
| Robot()      | Create an object of Robot class | None |
| forward(x)      | Move robot x steps forward      |   Number of steps |
| reverse(x) | Move robot x steps backwards     |    Number of steps |
| left(x) | Turn the robot x steps anti-clockwise      |    Number of steps |
| right(x) | Turn the robot x steps clockwise      |    Number of steps |
| stop() | Stop the robot where it is      |    None |
| set_led_green(x) | Turn green led on/off      |    state |
| set_led_red(x) | Turn red led on/off      |    state |
| cleanup() | Cleanup the GPIO Pins      |    None |
| reset() | Reset the robot to it's start position      |    None |
| cont_forward() | Move robot forward indefinitely      |    None |
| cont_reverse() | Move robot backwards indefinitely      |    None |
| cont_left() | Turn robot anti-clockwise indefinitely      |    None |
| cont_right() | Turn robot clockwise indefinitely      |    None |
| follow_path(x) | Have the robot follow a given path      |    path |
| change_rot(a, b) | Change the rotation of the robot from a to b      |    current rotation, goal rotation |
| get_pos() | Returns the position of the robot      |    None |
| get_rot() | Returns the rotation of the robot      |    None |
| add_obstacles(x) | Add obstacles to the grid      |    co-ordinates of obstacles |
| reset_obstacles() | Reset the obstacles on the grid      |    None |
| pathfind(a, b) | Returns a path from a to b avoiding obstacles      |    start, end |
| set_start_pos(x, y) | Set the start position of robot      |    x coordinate, y coordinate |
| set_start_pos(x) | Set the start rotation of robot      |    rotation |
| get_start_pos() | Returns start position of robot      |    None |
| get_start_rot() | Returns start rotation of robot      |    None |
| print_grid() | Prints out a 2D map of the grid showing obstacles      |    None |
| getPosition() | Returns the position of the node      |    None |
| take_photo(x) | Takes a photograph      |    Filename x |
| detect_colour(x) | Calculates an images colour, returns "red", "green", or "blue"      |    Filename x |
| detect_obstacle() | Returns True is an obstacle is detected, False if not      |    None |
| wait_for_obstacle() | Waits for an obstacle and returns True when one is detected. If no obstacle is detected within 10 seconds, returns False      |    None |
| red_on() | Turns on the red LED      |    None |
| red_off() | Turns off the red LED      |    None |
| red_flash() | Flashes the the red LED      |    None |
| blue_on() | Turns on the blue LED      |    None |
| blue_off() | Turns off the blue LED      |    None |
| blue_flash() | Flashes the the blue LED      |    None |
| yellow_on() | Turns on the yellow LED      |    None |
| yellow_off() | Turns off the yellow LED      |    None |
| yellow_flash() | Flashes the the yellow LED      |    None |
| get_distance() | Calculates and returns the distance to the nearest object in centimeters      |    None |


**1. Introduction:**

The robot will use a grid world as a means of movement. Each movement will be in the form of 1 unit or step.
The grid size is currently set to 10 x 10. any movement that will move the robot out its bounds won't be allowed. 
Therefore certain features can only be used while in the presence of the robot as it moves the robot out the grid and needs to be physically reset back to the start position. The robot also needs to be reset at the end of every script, see the section on Resetting the Robot below for more information.

The grid world is a 10 x 10 matrix with position (0,0) at the bottom right.

When moving the robot forward and backwards, the robot will move 1 grid position/ or step in that direction at a time.

When turning the robot, each step will move the robot 45 degrees either clockwise or anti-clockwise. 

The values between 0 and 7 represent the rotation of the robot.

![](https://github.com/Ruenzic/HonoursProject/blob/master/10%20x%2010%20grid.jpg)
![](https://github.com/Ruenzic/HonoursProject/blob/master/directions.png)

 
**2. Getting Started:**

- Import the module

    `>>> from RobotModule import *`

- Initialization of class object

    `>>> r = Robot()`

- Set start position of robot

    `>>> r.set_start_pos(0,0) #Default is set to (0,0)`

- Set start rotation of robot

    `>>> r.set_start_rot(0) #Default is set to 0`

**3. Using the Grid World:**

Note: Almost all the methods that return a position will return a list of size 2. Containing the x and y co-ordinates in that order. An example of how to access elements in a list is below:

    `>>> a = [2,3]
     >>> len(a)
     2
     >>> a[0] # Returns x value (first element)
     2
     >>> a[1] # Returns y value (last element)
     3`

- Get the current position of the robot

    `>>> r.get_pos()
     [0,0]`

- Get the current rotation of the robot

   `>>> r.get_rot()
    0`

- Print out the grid map

   `>>> r.print_grid() #Obstacles are shown with a '1' on the map.`

**4. Obstacles on the Grid:**

- Adding obstacles to the map

    `>>> r.add_obstacles([[2,2],[3,2],[4,2]]) # A 2D array containing [x,y] co-ordinates` 

- Resetting the map

    `>>> r.reset_obstacles() # Will clear the map of all obstacles`

**5. Controlling the Motors:**

- Move the robot forward

    `>>> r.forward(1) # With no arguments the robot will move 1 step`

- Move the robot backwards

    `>>> r.reverse(1) # With no arguments the robot will move 1 step`

- Rotate the robot to the left

    `>>> r.left(1) # With no arguments the robot will turn 1 step`

- Rotate the robot to the right

    `>>> r.right(1) # With no arguments the robot will turn 1 step`

**6. Free Roam:**

- cont forward

    `>>> r.cont_forward()`

- cont reverse

    `>>> r.cont_reverse()`

- cont left

    `>>> r.cont_left()`

- cont right

    `>>> r.cont_right()`

**7. Pathfinding:**

- Use A* pathfinding to find a path from 1 spot to another, avoiding obstacles

    `>>> path_nodes = r.pathfind([0,0],[8,8]) # Returns an array of nodes to be used as an argument for follow_path method`

- Follow the path returned by the pathfinding method

    `>>> r.follow_path(path_nodes) # path_nodes variable from pathfinding method above`

**8. Working with the Nodes:**

- get the position of the node

    `>>> node.getPosition()`

**9. Resetting the Robot:**

- Reset the robot to its starting position & rotation

    `>>> r.reset()`

- Cleanup the GPIO pins

    `>>> r.cleanup()`

**10. Using the LEDs:**

- Turning on the LEDs

    `>>> r.led.red_on()`

    `>>> r.led.blue_on()`

    `>>> r.led.yellow_on()`

- Turning off the LEDs

    `>>> r.led.red_off()`

    `>>> r.led.blue_off()`

    `>>> r.led.yellow_off()`

- Flashing the LEDs

    `>>> r.led.red_flash()`

    `>>> r.led.blue_flash()`

    `>>> r.led.yellow_flash()`

**11. Using the Infrared (IR) Sensor:**

- Detecting an obstacle

    `>>> detected = r.ir.detect_obstacle()`

- Waiting for an obstacle

    `>>> detected = r.ir.wait_for_obstacle()`

**12. Using the Ultrasonic (US) Sensor:**

- Calculating the distance to an object

    `>>> distance = r.ultrasonic.get_distance()`

**13. Using the Camera:**

- Taking a photograph

    `>>> photoName = "picture1"`

    `>>> r.camera.take_photo(photoName)`

- Detecting the colour of a photograph

    `>>> colour = r.camera.detect_colour(photoName)`