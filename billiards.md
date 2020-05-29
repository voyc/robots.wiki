
photo of billiards table
1. identify balls, pockets, rails
2. re-project to perfect rectangle

billiards-playing robot, with drone for eyes<br/>
    drone launches from robot, parks above the center of the table

step 1, drone and laptop
*   draw table on laptop, by tracing edges from the camera
*  interpolate for camera angle to get rectangular table
*  allow for drift if the camera moves
*  identify balls and pockets
*  draw lines between cue ball, object ball, pocket
*  do for each object ball
*  choose the most obtuse angle

step 2,
*  identify the cue, signal when it is aimed correctly

step 3
*  build robot that can shoot a que stroke
*  move in a rectangle around the table
*  retract wheels and drop into solid stance
*  gently place a hand on the table
*  fine-tune the aim based on drone video
*  deliver a straight stroke at specified speed

step 4
*  add strategy, speed, position of balls after the shot, plan three shots ahead

Library of photos of billiards tables in various stages of the game

Software to detect rails, pockets, balls, cue ball, cue.

AR billiards
* Cameras detect cue and cue action
* Detect balls, pocket, rails
* Reproduce the table in the viewscreen
* Draw ghostball and lines
* Advise easiest shot
* Advise proper aim and speed
* Beep when aimed correctly
* Negative feedback for tip right or left, backend right or left, too fast, too slow
