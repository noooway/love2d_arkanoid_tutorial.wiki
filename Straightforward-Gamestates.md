So far the game had only a single state, where all the action took place. 
However, a typical game also has a menu screen, a congratulations screen and some kind of a pause regime.
These different game modes are called gamestates. 
In this part, a simple implementation for such functionality is discussed. 

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/ch_2_rewrite/doc/img/2-03.png" width="500"/>
</p>


I want 4 gamestates: "menu", "game", "gamepaused", "gamefinished".

In the straightforward implementation it is enough to maintain a simple
variable `gamestate` to switch between the gamestates.
It is declared in the `main.lua` and the game starts from the "menu" state.
```lua
 local gamestate = "menu"
```

In each love callback we need if-else structure:

```lua
function love.update( dt )
   if gamestate == "menu" then
   .....
   elseif gamestate == "game" then
   .....
   elseif gamestate == "gamepaused" then
   .....
   elseif gamestate == "gamefinished" then
   .....
   end
end
```

In the "menu" the message is shown.
```lua
function love.draw()
   if gamestate == "menu" then
      love.graphics.print("Menu gamestate. Press Enter to continue.",
			  280, 250)
   elseif gamestate == "game" then
   .....
```
When Enter is pressed, the game starts, i.e. the state changes to the "game".
On Esc the game is exited. 
```lua
function love.keyreleased( key, code )
   if gamestate == "menu" then
      if key == "return" then
	 gamestate = "game"
      elseif key == 'escape' then
	 love.event.quit()
      end    
   elseif gamestate == "game" then
   .....
```

There is nothing to update update in this state, so the corresponding section
of `love.update` is empty:
```lua
function love.update( dt )
   if gamestate == "menu" then
   elseif gamestate == "game" then
   .....
```

For the "game" gamestate, we simply transfer contents of love.draw, love.update and from 
the previous part. In love.keyreleased there is a minor difference: on Esc instead of quitting, the
game switches to "gamepaused" state.

In the "gamepaused" state I want to freeze the ball and platform and display a message. 
This can be implemented if we draw the game objects but don't update them.
```lua
function love.draw()
   .....
   elseif gamestate == "gamepaused" then
      ball.draw()
      platform.draw()
      bricks.draw()
      walls.draw()
      love.graphics.print(
	 "Game is paused. Press Enter to continue or Esc to quit",
	 50, 50)
   elseif gamestate == "gamefinished" then
   .....
```
The update-part is empty.
The keyreleased is similar to "menu". 

The "gamefinished" state is entered when there are no more levels.
```lua
function switch_to_next_level( bricks, ball, levels )  --(\*1)
   if bricks.no_more_bricks then
      ..... 
      elseif levels.current_level >= #levels.sequence then
	 gamestate = "gamefinished"
      end
   end
end
```
(\*1): This function is moved from `levels` table. An explanation is below. 

It is similar to "menu" except that on Enter it resets the level counter and
restarts the game from the first level.
```lua
function love.keyreleased( key, code )
   .....
   elseif gamestate == "gamefinished" then
      if key == "return" then
	 levels.current_level = 1
	 level = levels.require_current_level()
	 bricks.construct_level( level )
	 ball.reposition()	 	 
	 gamestate = "game"
      elseif key == 'escape' then
	 love.event.quit()
      end    
   end
end
```

There is also one minor catch with `levels.switch_to_next_level`.
The `gamestate` variable is defined in the scope of `main.lua`.
If we simply pass it into this function, it will be passed by value and we won't be
able to change from "game" to "gamefinished".
There are several solutions to this problem; I simply move
this function from `levels` table to `main.lua`. 

```lua
function switch_to_next_level( bricks, ball, levels )
   if bricks.no_more_bricks then
      if levels.current_level < #levels.sequence then
	 levels.current_level = levels.current_level + 1
	 level = levels.require_current_level()
	 bricks.construct_level( level )
	 ball.reposition()	 	 
      elseif levels.current_level >= #levels.sequence then
	 gamestate = "gamefinished"
      end
   end
end
```