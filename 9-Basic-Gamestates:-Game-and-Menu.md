The core game mechanics is in place, and it is possible to think about some additional features.
Most games start from the main menu. This chapter describes some preliminary preparations necessary to implement it.

Typically, at the menu screen some buttons are displayed.
While I have not yet described how to implement them, at this point it is not hard to guess
that buttons are going to be just another game objects.
It fact, `Button` class is quite similar to the `Brick` class.

That means, that we would need call the buttons' constructor in `love.load` 
and place appropriate callbacks in the `love.update` and `love.draw`.
However, if we simply put them there, menu elements and game elements
will be updated and displayed simultaneously, overlapping, which we certainly do not want.
We need some kind of if-else system to select which objects to display right now.
It can be put at the top level, directly to `love.draw` and `love.update`, or we can
add some flags inside the objects.

There is a neater way to handle this — gamestates.
Gamestate holds information on what objects to update and display at the current moment of the game.
It is possible to transition between them to select different sets of objects. 
The whole game therefore is viewed as a sequence of gamestates.

I'm going to start from two gamestates - the menu, and the game; in the next part two more will be added - gamepaused and gamefinished.
The 'menu' state is the first one to appear, displaying a welcome screen.
The 'game' is where the actual game happens, with bricks, ball, platform, and the rest.
'Gamepaused' state is entered, when the player hits an 'Esc' button.
And finally there is also the end-game state, displaying a congratulation on finishing the game.

To implement the gamestates, I'm going to use [hump.gamestate](https://github.com/vrld/hump) library.
Its principle of operation is following: for each gamestate it is necessary to define
a number of callbacks similar to `love.load`, `love.update` and `love.draw`,
which are called when the gamestate is active.
We use `Gamestate.switch` function to switch between the gamestates. 
The first gamestate is activated from the `love.load()` callback.
Here is an example from the documentation:

```lua
local menu = {} --(*1)
local game = {}

function menu:draw()  --(*2)
   love.graphics.print("Press Enter to continue", 10, 10)
end

.....

function game:enter() --(*3)
   Entities.clear()
   -- setup entities here
end

function game:update(dt) --(*4)
   Entities.update(dt)
end

function game:draw() --(*4)
   Entities.draw()
end

function love.load() 
   Gamestate.registerEvents()
   Gamestate.switch(menu) --(*5)
end
```

(\*1) - Two gamestates are declared: `menu` and `game`.  
(\*2) - `draw` callback for the `menu` gamestate.  
(\*3) - `enter` callback is called each time when gamestate is entered.  
(\*4) - `draw` and `update` callbacks for the `game` gamestate.  
(\*5) - from the `love.load`, we switch to the first gamestate (`menu`).  

Ok, let's create the "menu" gamestate according to the example suggestion.
In `menu.lua`:

```lua
local Gamestate = require "gamestate" --(*1)
local game = game or require "game"
local love = love

local menu = menu or {}

if setfenv then
   setfenv(1, menu)
else
   _ENV = menu
end

state_name = "menu"

function menu:enter()  --(*2)
end

function menu:update( dt ) --(*3)
end

function menu:draw() -- (*3)
   love.graphics.print("Menu gamestate. Press Enter to continue", 10, 10)
end

function menu:keyreleased( key, code ) --(*4)
   if key == 'return' then      
	  Gamestate.switch( game )
   elseif  key == 'escape' then
	  love.event.quit()
   end    
end

function menu:leave() --(*2)
end

return menu
```

(\*1) A gamestate is just an ordinary Lua module; it is necessary to load other modules it depends
on. `"gamestate"` is obviously one of them. The second line is necessary to load "game" gamestate module. I'll explain it a bit later.  
(\*2) Right now we do not need any actions on entering or leaving "menu" gamestate, so 
appropriate callbacks are empty.  
(\*3) `update` function is currently emtpy; `draw` displays an introductory message.  
(\*4) The last defined callback is `menu:keyreleased`, which switches to
"game" gamestate if the "Enter" key is pressed (released, actually), or exits if "Esc" is pressed.

Next is the 'game' state.
Basically, it contains all the code we had in main.lua previously.
Except for different callback names.

Contents of love.load are moved to game:enter, love.update to game:update,
love.draw to game:draw.

The most noticeble difference is game:leave() callback.
It is a good practice to delete all unnecessary objects on leaving 
gamestate: call their destructors and delete references on them:

```lua
function game:leave()
   level_sequence = nil
   level_counter = nil
   level_filename = nil
   level = nil
   collider = nil
   ball = nil
   platform = nil
   bricks_container = nil
   walls_container = nil
end
```


The last thing is main.lua changes.
We need to initilize gamestates according to example.
Another nonobvious thing is that we have to
declare and preferably load tables for all gamestates in advance, since they can depend on one another. 
This is the reason for local game = game or require "game" line in menu.lua : 
We either use preloaded 'game' module or if it has not been loaded for some reason we load it manually.

```lua
local Gamestate = require "gamestate"
menu = {}
game = {}
local menu = require "menu"
local game = require "game"

function love.load()	
   Gamestate.registerEvents()
   Gamestate.switch( menu )
end

				  
function love.quit()
  print("Thanks for playing! Come back soon!")
end
```