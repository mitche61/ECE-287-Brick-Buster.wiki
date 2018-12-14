# Objective:
The goal of Brick Buster is to get rid of all of the bricks on the screen and to keep the ball from bouncing out of the bottom of the screen.

# How to Play:
## Inputs:
![pic](https://github.com/mitche61/ECE-287-Brick-Buster/blob/master/IMG_5772.jpg)
### Switches:
* rst -- SW[0] allows you to completely reset the game. This switch must always be on high (1) when playing.
* start_game -- SW[1] allows you to begin the game once you're on the begin game screen.
* begin_game -- SW[2] allows you to proceed from the "START GAME" screen to the begin game screen.
* angle_135 -- SW[15] allows you to start a level with the ball moving at 45 degrees.
* angle_up -- SW[16] allows you to start a level with the ball moving straight up.
* angle_45 -- SW[17] allows you to start a level with the ball moving at 135 degrees.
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
To go from the "START GAME" screen to the begin level 0 screen, slide rst and begin_game to high.
### Level 0:
Before starting level 0, the user may pre-position the paddle to wherever they desire. They may also select the starting angle of the ball using the angle_135, angle_up, angle_45 switches. To begin level 0, slide start_game to high. Level 0 is a simple round with 9 'bricks' placed at the top of the screen. The goal of this round is for the user to manipulate the paddle to keep the ball in the screen, while also eliminating the bricks from the top of the screen. Each brick disappears after being hit once on any side by the ball. Once the player gets rid of all the bricks, they will automatically transition to the "LEVEL UP" screen. To go from the "LEVEL UP" screen to the begin level 1 screen, slide start_game to low.
### Level 1:
Before starting level 1, the user may pre-position the paddle to wherever they desire. They may also select the starting angle of the ball using the angle_135, angle_up, angle_45 switches. To begin level 1, slide start_game to high. In addition to the rules of level 0, the goal of level 1 is for the player to overcome the red bricks. These bricks are stationary and never leave the screen, no manner how many times they are hit by the ball. These bricks adds additional complexity to the game as it prevents the user from being able to easily control the ball. Once the player gets rid of all the bricks, they will automatically transition to the "LEVEL UP" screen. To go from the "LEVEL UP" screen to the begin level 2 screen, slide start_game to low.
### Level 2:
Before starting level 2, the user may pre-position the paddle to wherever they desire. They may also select the starting angle of the ball using the angle_135, angle_up, angle_45 switches. To begin level 2, slide start_game to high. The goal of level 2 is the same as level 1, with the function of the red bricks being slightly different. Once the player gets rid of all the bricks, they will automatically transition to the "WINNER!" screen. To go from the "WINNER!" screen back to the begin level 0 screen, slide start_game to low.
### Losing:
If you lose any round at any point, you will be directed to the "LOSER!" screen. To go from the "LOSER!" screen back to the begin level 0 screen, slide start_game to low.