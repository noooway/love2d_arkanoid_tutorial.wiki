In this part I want to introduce a more sophisticated system for gamestates.

*screenshot*

When there are many objects in each state, it becomes cumbersome to use if-else to maintain gamestates.
It is more convenient to put each state into separate file.

Each gamestate is going to be a table, containing it's own draw, update and other love callbacks as well
as all the necessary game objects. Reference to this table is going to be stored in a global variable.
Each callback is going to be redirected to callback in the table. Transition between the gamestates is
going to be implemented simply by changing the global variable to point to another gamestate table. 

```lua
local gamestate = nil

function set_state( state_to_switch, ... )
  state_event('exit')
  gamestate = state_to_switch
  if gamestate.load then
     state_event('load', ... )
     gamestate.load = nil
  end
  state_event('enter', ... )
end

function state_event( func_name, ... )
   if gamestate and type( gamestate[func_name] ) == 'function' then
      gamestate[func_name](...)
   end
end
```

After that, in the `main.lua`
```lua
function love.update( dt )
   state_event( "update", dt )
end

function love.draw()
   state_event( "draw" )
end

function love.keyreleased( key, code )
   state_event( "keyreleased", key, code )
end

function love.quit()
  print("Thanks for playing! Come back soon!")
end
```

After that, each gamestate can be moved into a separate file.
For example, the "menu" state:
```lua
--local gamestate = require "gamestate"

local menu = {}

function menu.update( dt )
end

function menu.draw()
   love.graphics.print("Menu gamestate. Press Enter to continue.",
		       280, 250)
end

function menu.keyreleased( key, code )
   if key == "return" then
      set_state( game, {} )
   elseif key == 'escape' then
      love.event.quit()
   end    
end

return menu
```




