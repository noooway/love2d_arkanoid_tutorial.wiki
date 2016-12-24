Apart from the "menu" and the "game" gamestates it is also common to have "gamepaused" and "gamefinished" states.
The first one is activated, when, say, an "Esc" key is pressed, and the second one displays a congratulations screen at the end of the game. This chapter shows how to implement them.
Besides, I also want introduce certain modifications to the already defined "game" and "menu" states.

The "gamefinished" state is mostly similar to the current "menu" except for 
some changes in the `love.graphics.print` text:

```lua
.....

local gamefinished = gamefinished or {}

.....

state_name = "gamefinished"

function gamefinished:enter()
end

function gamefinished:update( dt )
end

function gamefinished:draw()
   love.graphics.print(
      "Congratulations, you have finished the game.\n" ..
      "Press Enter to restart or Esc to quit",              --(*1)
      10, 10)
end

.....
```
(\*1): I'll comment on how to implement reaction on "Esc" or "Enter" keys later. 

Transition to the "gamefinished" stated happens from the "game" state, when there are no more levels.
In previous parts, `love.event.quit()` was called in such cases. Now we need to change it to the transition to "gamefinished":
```lua
function game:enter()
   .....
   if level_counter > #level_sequence.sequence then
      Gamestate.switch( gamefinished )
   end
   .....
end


function switch_to_next_level()
   .....
   if level_counter > #level_sequence.sequence then
      Gamestate.switch( gamefinished )
   else
   .....
end
```

For the transition to the "gamepaused" state, we need to define `keyreleased` callback in the "game" state. 
There is a trick, however. 
We want to restore the state of the game objects -- bricks in the `bricks_container`, the position and the speed of the `ball`, and the `platform` -- after resuming from the pause. 
If we simply use `Gamestate.switch( gamepaused )` call, the game objects will be deleted on leaving the "game" state and then reconstructed on entering, effectively restarting the level.
The solution is to pass all the objects, which we want to save, to the "gamepaused" state, and then pass them back to "game" state.
The `Gamestate.switch` accepts an arbitrary table as a second argument.
We can pack all the necessary objects into this table.

```lua
function game:keyreleased( key, code )      --(*1)
   if key == 'escape' then                  --(*2)
          Gamestate.switch( gamepaused,     --(*3) 
                        { level_sequence = level_sequence,  --(*4)
                          level_counter = level_counter,
                          level = level,
                          collider = collider,
                          ball = ball,
                          platform = platform,
                          walls_container = walls_container,
                          bricks_container = bricks_container } )
   end
end
```
(\*1): In the "game" gamestate, we define `keyreleased` callback.  
(\*2): When "Esc" is pressed( released, actually ), we pause the game.  
(\*3): The first argument to the Gamestate.switch is the `gamepaused` state.  
(\*4): The second argument is a table packed with gameobjects, which state we don't want to loose 
on transition to another gamestate.  

The `gamepaused` module is generally similar to the `menu`.
However, it has to deal with those game objects:
```lua
.....

function gamepaused:enter( previous_state, ... )  --(*1)
   game_objects = ...  
end

function gamepaused:update( dt ) --(*2)
end

function gamepaused:draw()  
   for _,obj in pairs( game_objects ) do
      if type(obj) == "table" and obj.draw then
         obj:draw()  --(*3)
      end
   end
   self:cast_shadow() --(*4) 
   love.graphics.print(
      "Game is paused. Press Enter to continue or Esc to quit",
      10, 10)
end

function gamepaused:keyreleased( key, code )
   if key == 'return' then      
      Gamestate.switch( game, game_objects ) --(*5)
   elseif  key == 'escape' then
      love.event.quit()
   end    
end

function gamepaused:leave()
   game_objects = nil
end

function gamepaused:cast_shadow()  --(*4)
   local r, g, b, a = love.graphics.getColor( )
   love.graphics.setColor( 10, 10, 10, 100 )
   love.graphics.rectangle("fill",
                           0,
                           0,
                           love.window.getWidth(),
                           love.window.getHeight() )
   love.graphics.setColor( r, g, b, a )
end


return gamepaused
```
(\*1) It is necessary to store received game objects somewhere.  
(\*2) We do not need to update those objects.  
(\*3) However, we need to draw them. We draw each object, that is a table and has a draw method.  
(\*4) There is also some darkening effect.  
(\*5) FInally, we need to return received objects back to the 'game'   

We also need to update game:enter to make sure states of the game objects are restored.

```lua
function game:enter( previous_state, ... )
   args = ...

   level_sequence = args.level_sequence or require "levels/sequence"
   level_counter = args.level_counter or 1
   if level_counter > #level_sequence.sequence then
      Gamestate.switch( gamefinished )
   end
   level_filename = "levels/" .. level_sequence.sequence[ level_counter ]
   level = args.level or require( level_filename )
   collider = args.collider or HC.new()
   ball = args.ball or Ball:new( { collider = collider } )
   platform = args.platform or Platform:new( { collider = collider } )
   bricks_container = args.bricks_container or
      BricksContainer:new( { level = level,
                             collider = collider } )
   walls_container = args.walls_container or
      WallsContainer:new( { collider = collider } )
end
```

We need update in "menu"
```lua
function menu:keyreleased( key, code )
   if key == 'return' then      
      Gamestate.switch( game, {} )
   elseif  key == 'escape' then
      love.event.quit()
   end    
end
```

Finally, gamestates are convenient to manage level switches. 
In `switch_to_next_level` function we need to replace destruction and creation of objects
with `Gamestate.switch ( game, ... )`. We also have to pass new level number and
other objects we need not reconstruct.

```lua
function switch_to_next_level()
   if bricks_container.no_more_bricks then
	  level_counter = level_counter + 1
	  if level_counter > #level_sequence.sequence then
	 Gamestate.switch( gamefinished )
	  else
	 Gamestate.switch( game, { level_sequence = level_sequence,
	  		   level_counter = level_counter,
			   collider = collider,
			   walls_container = walls_container } )
	  end
   end
end
```

We can also update `Gamestate.switch( game )` in the "menu" and "gamefinished",
manually setting `level_counter` argument to 1.

```lua
function gamefinished:keyreleased( key, code )
   if key == 'return' then      
      Gamestate.switch( game, { level_counter = 1 } )
   elseif  key == 'escape' then
      love.event.quit()
   end    
end


function menu:keyreleased( key, code )
   if key == 'return' then      
      Gamestate.switch( game, { level_counter = 1 } )
   elseif  key == 'escape' then
      love.event.quit()
   end    
end
```

**TODO**  
Move this to the next part   
*Another non-obvious thing is that we have to
declare and preferably load tables for all gamestates in advance, since they can depend on one another. 
This is the reason for `local game = game or require "game"` line in `menu.lua` : 
We either use preloaded 'game' module or if it has not been loaded for some reason we load it manually.*
