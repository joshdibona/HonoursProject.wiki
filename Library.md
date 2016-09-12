**Library of Functions made available by the Robot Module**

The module uses python as its language, so it is expected that you in-turn use python while using this module :)

* 1. Introduction
* 2. Getting Started
* 3. Using the Grid World
* 4. Obstacles on the Grid
* 5. Controlling the Motors
* 6. Free Roam
* 7. Pathfinding
* 8. Resetting the Robot
* 9. Controlling the LEDs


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
| cleanup() | Cleanup the GPIO Pins      |    $1 |
| reset() | Reset the robot to it's start position      |    None |
| contForward() | Move robot forward indefinitely      |    None |
| contReverse() | Move robot backwards indefinitely      |    None |
| contLeft() | Turn robot anti-clockwise indefinitely      |    None |
| contRight() | Turn robot clockwise indefinitely      |    None |
| follow_path(x) | Have the robot follow a given path      |    path |
| change_rot(a, b) | Change the rotation of the robot from a to b      |    current_rot, goal_rot |
| get_pos() | Returns the position of the robot      |    $1 |
| get_rot() | Returns the rotation of the robot      |    $1 |
| add_obstacles(x) | Add obstacles to the grid      |    obstacles |
| reset_obstacles() | Reset the obstacles on the grid      |    $1 |
| pathfind(a, b) | Returns a path from a to b avoiding obstacles      |    start_pos, goal_pos |
| set_start_pos(x, y, r) | Set the start position of robot      |    x, y, rotation |
| get_start_pos() | Returns start position of robot      |    $1 |
| get_start_rot() | Returns start rotation of robot      |    $1 |
| print_grid() | Prints out a 2D map of the grid showing obstacles      |    $1 |

**1. Introduction:**

The robot will use a grid world as a means of movement. Each movement will be in the form of 1 unit or step.
The grid size is currently set to 10 x 10. any movement that will move the robot out its bounds won't be allowed. 
Therefore certain features can only be used while in the presence of the robot as it moves the robot out the grid and needs to be physically reset back to the start position. The robot also needs to be reset at the end of every script, see the section on Resetting the Robot below for more information.

**2. Getting Started:**

- Import the module

    `>>> from RobotModule import *`

- Initialization

    `>>> r = Robot()`

- Set start pos
- Set start rot

**3. Using the Grid World:**

- Get pos
- Get rot
- print grid

**4. Obstacles on the Grid:**

- add obstacles
- reset obstacles

**5. Controlling the Motors:**

- forward
- reverse
- left
- right

**6. Free Roam:**

- cont forward
- cont reverse
- cont left
- cont right

**7. Pathfinding:**

- pathfind
- follow path

**8. Resetting the Robot:**

- reset (obstacle and normal)
- gpio cleanup

**9. Controlling the LEDs:**

- set_led_1
- set led_2

i might have changed these method names to the colours leds rather to make life easier
also change names to follow lower case xxx_xxx_xxx() format. 
change set_start to not include rotation, make that a seperate method