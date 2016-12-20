1) Split the tutorial in two major parts:  
Part I: Building Prototype  
&nbsp;&nbsp; Current  parts 1-11 + 12 Sound + 13 Gameover  
Part II: Adding Details  
&nbsp;&nbsp; Everything else.  
&nbsp;&nbsp; Make articles in this part short.  

Getting Part I into readable state is the top priority.

2) Replace HC with either bump or a manually written collision detection system.

3) Do something with OOP:  
Replace the current raw Lua approach with an external class library.  
Take a look at different libraries, choose one.   
Alternatively:  
Consider to avoid OOP altogether: https://love2d.org/forums/viewtopic.php?p=207046#p207075

Meanwhile: add an explanation to the class constructor idiom. 

4) Clearly mark OOP and Collision detection system as unnecessary for such a simple game. 

**Propagating changes:**  
1) After pt.6: add calls to Brick:destroy  
2) After pt.7: change the level file format.
3) After pt.8: changes in `switch_to_next_level`. 
