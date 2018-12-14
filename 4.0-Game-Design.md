# Code Layout:
Our "Brick Buster" game runs on six modules: "Phase_2" which executes the majority of the game's logic, "VGA_generator" which controls the VGA, "updateCLK" which controls the speed of the ball, "updatePaddleClk" which controls the speed of the paddle, "clk_reduce" which reduces the clock speed from 50 MHz to 25 MHz, and "kbInput" which controls the movement of the paddle.
"Phase_2" implements all objects (ball, paddle, blocks, screen borders), all collisions (ball to block, ball to paddle, ball to screen border), a Finite State Machine for the motion of the ball and the "disappearance" of the blocks, a sequential always block for the motion of the paddle, a sequential always block to define the screen border, and a Finite State Machine for the screens. 

# VGA Controller:
The VGA Controller was referenced from another ECE 287 project from a previous year (listed in Citations). This code is also copied below:

![q](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/VGA_generator.PNG)

# Drawing Objects:
We drew our objects as squares/rectangles by defining one pixel (named x_object y_object) as the top left corner of the object then defining its size through the counter. For example, this statement draws the paddle and makes it a height of 15 and a width of 80: assign paddle = (xCounter >= x_pad && xCounter <= x_pad + 8'd80 && yCounter >= y_pad && yCounter <= y_pad + 8'd15);.


# Defining Collisions: 
We defined collisions by identifying the x and y coordinates of each brick, ball, paddle, and border. Whenever a set of coordinates of the ball overlapped with those of another object, the ball would process that information, and bounce in an appropriate direction.

# Finite State Machines:
We had three main finite state machines, one to control the motion of the ball, one to control the motion of the paddle, and one to control which screen was being displayed.
## Ball Motion:
The ball starts each level resting on top of the paddle in the center of the screen. The user can decide what direction the ball will begin moving using switches SW[17], SW[16], and SW[15]. Depending on the chosen switch, the ball will then proceed to move at either an angle of 135 degrees, up, or 45 degrees respectively. Once the game has begun, the ball will continue to move in one of six directions: up and down, and at angles of 45, 135, 225, and 315 degrees. With each collision, the ball will move to a new state, altering its direction.    
An example of one of the these states (combinational and sequential) can be seen below:

![l](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/State%20Machine.PNG)

![w](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/ball_move_up.PNG)

![x](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/ball_move_up2.PNG)

## Paddle Motion:
Unlike the balls motion, the motion of the paddle was purely defined by the user input and the paddles location on the screen. When the user presses KEY[1], if the paddle isn't already pressed against the left side of the screen, the paddle will slowly increment to the left. Similarly, when the user presses KEY[0], if the paddle isn't already pressed against the right side of the screen, the paddle will slowly increment to the left. This motion was accomplished using an always block and a module, as seen below:

![y](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/kbInput.PNG)

![z](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/Paddle_positioning.PNG)

## Screen Display:
The screen selection was accomplished through a series of signals. These signals included start_game, begin_game, rst, status_lose, and status_win. Their implementation and usage can be seen below:

![f](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/screen_state_machine.PNG)

![a](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/Screen_Decision.PNG)


# Adding levels:
Adding levels was tricky. Initially, we wanted to reuse the code from level one and simply "add features". After many attempts, we decided to resort to the long and repetitive technique of adding on to the original state machine with level 2 versions of each action.
## Level 0:
Level 0 is a simple round with 9 'bricks' placed at the top of the screen. The goal of this round is for the user to manipulate the paddle to keep the ball in the screen, while also eliminating the bricks from the top of the screen. Each brick disappears after being hit once on any side by the ball. The player moves on to the next level if they eliminate all of the bricks. The player loses if the ball falls off of the bottom of the screen.
## Level 1:
In addition to the rules of level 0, the player must not overcome the additional 'deflector brick'. This brick is stationary and never leaves the screen, no manner how many times it is hit by the ball. This brick adds additional complexity to the game as it prevents the user from being able to easily control the ball.

# Potential additions:
