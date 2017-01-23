**Current Goals**  
1. Finish Chapter 2.  
2. Write a version of code using classes.  
3. Decide, whether to use classes for ch 3 or not.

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
