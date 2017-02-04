In this part I want to introduce a more sophisticated gamestates system.

*screenshot*

As the number of game objects increases, it becomes more cumbersome to use if-else to maintain gamestates.
It is more convenient to put each gamestate into a separate file.

The scheme is following: each gamestate is a table, containing it's own `draw`, `update` and other love callbacks, 
as well as all the necessary game objects. Reference to this table is stored in a special variable.
Each `love.callback` is redirected to `gamestate.callback` in the gamestate table. Transition between the gamestates is achieved by changing the variable to point to another gamestate table. 

Let's start from the `gamestates` module. It defines a variable `current_state` that points to the 
currently active gamestate, and two functions: `set_state` and `state_event` - 
responsible for switching gamestates and redirecting callbacks. 
```lua
local gamestates = {}

local current_state = nil                                   --(*1)

function gamestates.set_state( new_state, ... )
  gamestates.state_event( 'exit' )
  current_state = new_state
  if current_state.load then
     gamestates.state_event( 'load', ... )
     current_state.load = nil
  end
  gamestates.state_event( 'enter', ... )
end

function gamestates.state_event( function_name, ... )       --(*3)
   if current_state and type( current_state[function_name] ) == 'function' then
      current_state[function_name](...)
   end
end

return gamestates
```

Redirection of callbacks in the `main.lua` is done with the
following definitions: 
```lua
function love.update( dt )
   gamestates.state_event( "update", dt )
end

function love.draw()
   gamestates.state_event( "draw" )
end

function love.keyreleased( key, code )
   gamestates.state_event( "keyreleased", key, code )
end
```

After that, each gamestate can be moved into a separate file.
For example, the `menu.lua` for the "menu" state is:
```lua
local menu = {}

function menu.update( dt )
end

function menu.draw()
   love.graphics.print("Menu gamestate. Press Enter to continue.",
		       280, 250)
end

function menu.keyreleased( key, code )
   if key == "return" then
      gamestates.set_state( game, { current_level = 1 } )
   elseif key == 'escape' then
      love.event.quit()
   end    
end

return menu
```

The usefulness of such approach can be seen in "game" gamestate:
all game objects are now belong to this state.
```lua
--local gamestate = require "gamestate"

local ball = require "ball"
local platform = require "platform"
local bricks = require "bricks"
local walls = require "walls"
local collisions = require "collisions"
local levels = require "levels"

local game = {}

function game.load( ... )
   walls.construct_walls()
end

function game.enter( ... )
   args = ...
   levels.current_level = args.current_level or 1
   local level = levels.require_current_level()
   bricks.construct_level( level )
   ball.reposition()   
end

function game.update( dt )
   ball.update( dt )
   platform.update( dt )
   bricks.update( dt )
   walls.update( dt )
   collisions.resolve_collisions( ball, platform, walls, bricks )
   game.switch_to_next_level( bricks, ball, levels )
end

function game.draw()
   ball.draw()
   platform.draw()
   bricks.draw()
   walls.draw()
end

function game.keyreleased( key, code )
   if key == 'c' then
      bricks.clear_current_level_bricks()
   elseif  key == 'escape' then
      set_state( gamepaused, { ball, platform, bricks, walls } )
   end    
end

function game.switch_to_next_level( bricks, ball, levels )
   if bricks.no_more_bricks then
      if levels.current_level < #levels.sequence then
	 levels.current_level = levels.current_level + 1
	 level = levels.require_current_level()
	 bricks.construct_level( level )
	 ball.reposition()
      else
	 set_state( gamefinished )
      end
   end
end

return game
```

There are several minor subtleties.
First one regards the requiring of "gamestates" module. 
`gamestate` variable is local to this module. 
Because of that, each time this module is going to be required, the new `gamestate` variable going
to be created. We don't need this. Therefore, `gamestate` module is required only in the `main.lua`. 
And it is required before any other gamestates. And it has to be global instead of local.
```lua
gamestate = require "gamestate"
.....
menu = require "menu"
game = require "game"
gamepaused = require "gamepaused"
gamefinished = require "gamefinished"
```

Second. 
In menu there is a line to switch to the "game" gamestate: `set_state( game, {} )`. 
`game` is just an ordinary variable. If it is not defined at the moment of requiring the 
`menu.lua` it's value will be `nil`. But to correctly switch gamestates it is necessary that 
it pointed to the table `game` containing all the gamefunctions. To avoid such situation,
it is necessary to declare table corresponding to gamestates in advance and only then require them.
```lua
menu = {}
game = {}
gamepaused = {}
gamefinished = {}
menu = require "menu"
game = require "game"
gamepaused = require "gamepaused"
gamefinished = require "gamefinished"
```

Third.
In the "gamepaused" state the ball, the platform, the bricks are not available.
It is necessary to pass them as arguments in the `set_state` call.
```lua
function game.keyreleased( key, code )
   .....
   elseif  key == 'escape' then
      set_state( gamepaused, { ball, platform, bricks, walls } )
   end    
end
```

In the `gamepaused.lua` it is necessary to store the received game objects somewhere. 
I use `local game_objects` variable, available to the whole module.
```lua
local game_objects = {}

function gamepaused.enter( ... )
   game_objects = ...
end

function gamepaused.draw()
   for _, obj in pairs( game_objects ) do
      if type(obj) == "table" and obj.draw then
	 obj.draw()
      end
   end
   love.graphics.print(
      "Game is paused. Press Enter to continue or Esc to quit",
      50, 50)
end

function gamepaused.exit()
   game_objects = nil 
end
```

Fourth.
The "game" gamestate is entered from the "menu", "gamefinished" and "gamepaused" states.
When it is entered the first time, it is convenient to construct the walls, because they
do not change during the game.
```lua
function game.load( ... )
   walls.construct_walls()
end
```

When "game" is entered from the "menu" or from the "gamefinished" it should start from
the first level. When it is resumed from the "gamepaused", it should continue from the point
where it stopped. It is convenient to pass the level number into `game.enter` as an optional argument.
If it is present, corresponding level is loaded. If it is missing, it is assumed that all objects are
already in place and it is safe to continue:
```lua
function game.enter( ... )
   args = ...
   if args.current_level then
      levels.current_level = args.current_level
      local level = levels.require_current_level()
      bricks.construct_level( level )      
      ball.reposition()   
   end      
end
```

Using such an approach, transitions from the "menu" and "gamefinished" are
```lua
function menu.keyreleased( key, code )
   if key == "return" then
      set_state( game, { current_level = 1 } )
   elseif key == 'escape' then
      love.event.quit()
   end    
end

function gamefinished.keyreleased( key, code )
   if key == "return" then
      set_state( game, { current_level = 1 } )
   elseif key == 'escape' then
      love.event.quit()
   end    
end
```

Is is also convenient to use it to switch between the levels:
```lua
function game.switch_to_next_level( bricks, ball, levels )
   if bricks.no_more_bricks then
      if levels.current_level < #levels.sequence then
	 set_state( game, { current_level = levels.current_level + 1 } )
	 --levels.current_level = levels.current_level + 1
	 -- level = levels.require_current_level()
	 -- bricks.construct_level( level )
	 -- ball.reposition()
      else
	 set_state( gamefinished )
      end
   end
end
``` 