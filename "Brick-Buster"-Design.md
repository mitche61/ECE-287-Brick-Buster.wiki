## Code Layout:
Our "Brick Buster" game runs on six modules: "Phase_2" which executes the majority of the game's logic, "VGA_generator" which controls the VGA, "updateCLK" which controls the speed of the ball, "updatePaddleClk" which controls the speed of the paddle, "clk_reduce" which reduces the clock speed from 50 MHz to 25 MHz, and "kbInput" which controls the movement of the paddle.
"Phase_2" implements all objects (ball, paddle, blocks, screen borders), all collisions (ball to block, ball to paddle, ball to screen border), a Finite State Machine for the motion of the ball and the "disappearance" of the blocks, a sequential always block for the motion of the paddle, a sequential always block to define the screen border, and a Finite State Machine for the screens. 

## VGA Controller:
The VGA Controller was referenced from another ECE 287 project from a previous year (listed in Citations). This code is also copied below:

![q](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/VGA_generator.PNG)

## Drawing Objects and Making them Move:
We drew our objects as squares/rectangles by defining one pixel (named x_object y_object) as the top left corner of the object then defining its size through the counter. For example, this statement draws the paddle and makes it a height of 15 and a width of 80: assign paddle = (xCounter >= x_pad && xCounter <= x_pad + 8'd80 && yCounter >= y_pad && yCounter <= y_pad + 8'd15);.


## Defining Collisions: 
We defined collisions by identifying the x and y coordinates of each brick, ball, paddle, and border. Whenever a set of coordinates of the ball overlapped with those of another object, the ball would process that information, and bounce in an appropriate direction.

## Finite State Machines:
We had three main finite state machines, one to control the motion of the ball, one to control the motion of the paddle, and one to control which screen was being displayed.

## Adding levels:
Adding levels was tricky. Initially, we wanted to reuse the code from level one and simply "add features". After many attempts, we decided to resort to the long and repetitive technique of adding on to the original state machine with level 2 versions of each action. To get to from level zero to level one you must first win level zero and go through a "LEVEL UP" screen. Once you win level two you win the game and come to a "WINNER!" screen. If  you lose at any point you come to a "LOSER!" screen.

## Potential additions:
