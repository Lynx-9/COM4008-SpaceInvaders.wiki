## Requirement:
- The four green barriers should diminish every time they are shot by both the invaders
and the defender/player.
- The player loses a life and respawns (until run out of lives) when shot by an invader.

The code was made using examples from the lecture notebook with changes made, allowing the code to work with other files linking in.
- No known issues with final code.

## Issues encountered and commits made:

### Commit 1 - Barrier class and shape.

In this commit I created the barrier.py file which holds the shape of the barriers and the Block class. The Block class creates each individual block in the barrier and defines the colour and size of each.

### Commit 2 - Barrier class
In this commit I had to fix an issue that I had encountered. 
- When trying to call the shape variable into a function, the code kept erroring as the shape variable was all capitals. This made calling and typing the variable name into the function difficult and hard to read. 
Due to this, I changed it to all lowercase and then the code worked and errors were easier to spot.

### Commit 3 - Full barrier showing on Barrier testing.py 
This commit fixed a previous error encountered when the barrier shape was not showing on screen or only a few X markers were showing as blocks when trying to display the barrier.
I fixed this issue by placing the code "shape = [list(row) for row in shape]" into the program below list holding the shape format. This converted the shape string into a list of characters which allowed the full barrier to be shown on screen.

In this commit, I also created the barrier class, which created the barriers that are shown on the screen now and added them to a group. The issue I encountered here was that the full barrier was showing on screen however it was not in the right position on the screen.
To fix this, I added in the x and y coordinates when I called the class in the main program.#

### Commit 4 - All 3 barriers now showing on screen.
In this commit, I had issues looping the code to create 3 barriers. I attempted to do this for a while and then chose to program the second and third barriers inefficiently. this meant that I used 3 barrier classes which is not efficient code as it crowded the coding space and made it harder to find and correct errors. It is not an ideal solution and I was planning on returning back to it, however communication issues arose in the group and this code was incorporated into the main program before I simplified it. 

### Commit 5 - Barriers showing and spaced evenly across the screen
This commit only involved placing the coordinates of each barrier into the main code and tweaking them individually until they were spaced evenly.
I also created a 4th barrier to fulfil the requirement.

* At this point, I was told to carry on with another section of another requirement so I moved onto the player lives.

### Commit 5 - Player lives showing and working when player is hit by laser. However player icon will not move past midway.
In this commit, I originally wanted to use an image to display the player's lives, however due to time constraints, I was unable to. This meant that I turned to a simpler option of just displaying text in the top left corner that said "Lives = " and the number of lives left.
This worked a lot better and I was then able to link this to the player being hit by the invader's bombs. 
This caused some issues as the player icon would not move past midway due to the code trying to reset the players position. To fix this, I removed my exception and reset codes which then allowed the player to move properly.
