**Current Goals**  
1. Start to advertise to receive feedback on Ch1 and Ch2.    
2. Proceed to Chapter 3.      
3. Write a version of Chapter 2 using classes.   
4. Update graphics and sound: team up with/commission artist and sound effects guy. 

**Ideas**  
1) Split the tutorial in three major parts:  
Chapter I: Building Prototype  
&nbsp;&nbsp; Basic arkanoid game like here: https://love2d.org/forums/viewtopic.php?f=14&t=82999  
Chapter II: Maintainable Code  
&nbsp;&nbsp; Current  parts 1-11 + 12 Sound + 13 Gameover  
Part III: Adding Details  
&nbsp;&nbsp; Everything else.  
&nbsp;&nbsp; Make articles in this part short.  

2) Rewrite modules without setenv. 
Consider to discuss setenv in optional section. 

3) Replace HC with either bump or a manually written collision detection system.

4) Do something with OOP:  
Add some corrections to class constructor idiom suggested in
https://love2d.org/forums/viewtopic.php?f=14&t=83240  
Alternatively:    
Replace the current raw Lua approach with an external class library.  
Take a look at different libraries, choose one.   
Alternatively:  
Consider to avoid OOP altogether: https://love2d.org/forums/viewtopic.php?p=207046#p207075

5) Clearly mark OOP and Collision detection system as unnecessary for such a simple game. 


**Propagating changes:**  
1) After pt.6: add calls to Brick:destroy  
2) After pt.7: change the level file format.  
3) After pt.8: changes in `switch_to_next_level`.   
4) After pt.8 in mousereleased callback: button == 'l' or button == 1  ( for love.0.10.* )

5) After 1.05 in levels.switch_to_next_level replace elseif with else

6) Remove ball from switch_to_next_level  
7) local small_shift_to_prevent_overlap = 0.1 in check_rectangles_overlap