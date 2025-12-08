### First Draft
Original code was made by copying from the lecture examples with small changes done to attempt to combine the two, having both collision as well as letting invaders move across the screen.

The end result was collision not working and the tops of invaders still appearing when they moved down a row, this was because of the draw_invaders being inside the while running = True loop, resulting in constant creation of new invaders with only the top of the invaders showing when moving down a row because of the image used for the invaders having a black barrier around them

Known issue of: 
 - constant creation of new invaders making collision system not work
### Major change 1 "*Major update to movement system of both player and enemy*"
The draw_invaders code was placed outside the game loop to stop new invaders constantly being drawn over each other (which used to result in 10000 new invaders every few seconds)

moving the draw_invaders code outside the loop caused the old movement system from the lecture to no longer work and so a new system with a global value of speed for the invaders was made to allow them to move across the screen properly, this also caused the shooting and collision code to work correctly and delete invaders from the game when they were shot.

code was then added to the invaders so that each invader would randomly choose a number between 0 - 100000 with an if greater than 'number' then determining if the invader would drop a bomb or not with code to handle deleting the bomb if it hits the edge of the screen as well as framework for the player getting hit.

code was added to have three different start and end rows for the 3 different invaders so that the pattern of enemies lines up with the game, old global invader speed keeps them in sync as they are all classed as invaders.
a key.repeat line was added to stop the need for constantly pressing the left/right key to move. this wouldn't allow the player to move while shooting.

Known issues of:
 - incomplete basic player controls, not a streamlined experience
#### Minor change
Added the ability for the invaders to speed up slightly when one is killed.
### Major change 2 "*Update to make importing of Jacks code work*"
Made the SpaceInvadersBase file able to import Jack's 'player.py' and 'laser.py' code. this process was started by commenting out previous player control code taken from lectures to avoid conflicts and to make finding issues with importing easier to find while also copying the Game class from 'main.py' to make the code work correctly.

To make Jack's code work with mine I had to change how the laser code worked slightly as when attempting to run there were constant errors of laser not being found, this was fixed by adding in "for laser in game.player.sprite.lasers:" and indenting the old code within it, changing the laser destruction code to Jack's new laser.kill() code.

A slight change was made to the bomb so that it was updated to work with Jack's code, adding a small print statement as well to confirm the system worked.

A slight alteration was made to Jack's code, changing the self.speed value to a fixed value.
### Major change 3 "*added compatibility to work with Barrier code*"
Imported Georgina's Barrier code as well as a few snippets to make everything work correctly and have barriers show on screen and then modifying laser and bomb code so that blocks of the barrier would be removed when the barrier is hit by either, not 100% reliability with block deletion.

Also deleted old player control code which was commented out earlier to improve readability (and no longer needed as reference for laser and bomb code)

Known issue of:
 - barrier block destruction is not 100% reliable, sometimes destroys none and sometimes multiple, Applies to both bomb and laser code
### Major change 4 "*Changes to barrier collision code*"
Both the laser and bomb code was fixed to delete blocks from the barriers, laser code was changed minimally by deleting 'break' code as it was unnecessary and causing issues. Bomb code was changed by moving where and how the bombs were removed so that barrier would break correctly