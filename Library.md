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

add a big table with operation - result containing all methods here

| Operation        | Result           | Cool  |
| ------------- |:-------------:| -----:|
| Robot()      | right-aligned | $1600 |
| Forward(steps)      | centered      |   $12 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |
| Reverse(steps) | are neat      |    $1 |

**1. Introduction:**

The robot will use a grid world as a means of movement. Each movement will be in the form of 1 unit or step.
The grid size is currently set to 10 x 10. any movement that will move the robot out its bounds won't be allowed. 
Therefore certain features can only be used while in the presence of the robot as it moves the robot out the grid and needs to be physically reset back to the start position. The robot also needs to be reset at the end of every script, see the section on Resetting the Robot below for more information.

**2. Getting Started:**

- Import the module

    `from RobotModule import *`

- Initialization

    `r = Robot()`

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