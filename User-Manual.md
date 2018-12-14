# Objective:
The goal of Brick Buster is to get rid of all of the bricks on the screen and to keep the ball from bouncing out of the bottom of the screen.

# How to Play:
## Inputs:
![pic](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/IMG_5769.jpg)
### Switches:
* rst -- SW[0] allows you to completely reset the game. This switch must always be on high (1) when playing.
* start_game -- SW[1] allows you to begin the game once you're on the begin game screen.
* begin_game -- SW[2] allows you to proceed from the "START GAME" screen to the begin game screen.
### Buttons:
* right -- KEY[0] allows you to move the paddle to the right. The paddle stops motion once you hit the right side of the screen.
* left -- KEY[1] allows you to move the paddle to the left. The paddle stops motion once you hit the left side of the screen.
## Features:
* Ball -- this is the light blue square. When playing, this object will bounce around the screen at appropriate angles.
* Blue Bricks -- there are nine of these objects in each round, always displayed in the same positions at the top of the screen. When you hit a blue brick with the ball, the brick hit will disappear.
* Red Bricks -- there are three of these objects (two in level 1 and one in level 2). In level 1, the red bricks are stationary and serve to deflect the ball from its path. In level 2, the red brick oscillates back and forth across the screen, deflecting the ball from its path.
* Paddle -- this is the black object located at the bottom of the screen. At the beginning of a level, the ball will be found resting on it. The paddle bounces the ball, keeping it from leaving the bottom of the screen.
* Score Display -- on the hex display, HEX[6] shows you the level you are on (0-2) and HEX[4] shows you the number of bricks that you have hit in the level.
## Play a Game:
