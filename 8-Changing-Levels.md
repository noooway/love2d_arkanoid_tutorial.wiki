The next logical step is to deal with the change of levels when there are no more bricks.
For testing purposes I define another level similar to `01.lua` with just minor rearrangements to make it distinct.

```lua
return {
   name = "second",
   bricks = {
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {1, 1, 1, 1, 1, 1, 1, 1, 1, 1},
      {2, 2, 2, 2, 2, 2, 2, 2, 2, 2},
      {3, 3, 3, 3, 3, 3, 3, 3, 3, 3},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
      {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   }
}
```

Levels are switched when there are no more bricks. 
So, we need a function inside the `BricksContainer` that is going to check, how many bricks are left.
To switch to the next level, it is necessary to read the level from file, create corresponding brick arrangement, reposition the ball and the platform, and update the level counter.
These actions involve interaction with different objects, that `bricks_container` doesn't have access to.
Those objects are defined in the `main.lua` and that is the place where they should be manipulated. 
Therefore, an idea is following: during the update phase, `bricks_container` checks the number of remaining blocks.
If there are none, it raises a flag. This flag is checked at the end of `love.update` callback at the `main.lua`.

```lua
function love.update( dt )
   .....
   bricks_container:update( dt )
   .....
   resolve_collisions( dt )
   switch_to_next_level()
end

function BricksContainer:update( dt )
   .....
   self:check_if_no_more_bricks()
end

function BricksContainer:check_if_no_more_bricks()
   local empty_row = true
   for _, brick_row in pairs( self.bricks ) do
      if next( brick_row ) == nil then
         empty_row = empty_row and true 
      else
         empty_row = empty_row and false 
      end
   end
   self.no_more_bricks = empty_row
end
```

Just for consistency I also add the `no_more_bricks` field to the constructor.
```lua
function BricksContainer:new( o )
   ...
   if not o.level then
	  o:default_level_construction_procedure()
   else
	  o:construct_from_level()
   end
   o.no_more_bricks = o.no_more_bricks or false
   return o
end
```

What should a 'switch to next level' function do?
First, it should check bricks_container.no_more_bricks flag.
Then it should destroy all object we do not need any longer and modify those, that are necessary for the next level.
Then It should destroy all unnecessary game objects and then create new ones.
Bricks map should be created from different level file and ball and platform should be repositioned to 
initial place. There is no need to touch walls.
In practice, it is simpler to destroy and construct new objects

```lua
function switch_to_next_level()
   if bricks_container.no_more_bricks then
	  ball = nil
	  platform = nil
	  bricks_container = nil
	  level_counter = level_counter + 1
	  if level_counter > #level_sequence.sequence then
	 love.event.quit()
	  else
	 level_filename = "levels/" .. level_sequence.sequence[ level_counter ]
	 level = require( level_filename )
	 ball = Ball:new( { collider = collider } )
	 platform = Platform:new( { collider = collider } )
	 bricks_container = BricksContainer:new( { level = level,
						   collider = collider } )
	  end
   end
end
```


The one last thing is we need some machinery to handle order of levels.
This is done by creating levels/sequence.lua module, which is going to store level files in needed order.

```lua
local level_sequence = {}

if setfenv then
   setfenv(1, level) -- for 5.1
else
   _ENV = level -- for 5.2
end

name = "level_sequence" 

sequence = {
   "01",
   "02",
}

return level_sequence
```


Then at level switch we maintain a current level and extract relevant filename from sequence field.

```lua
function switch_to_next_level()
   if bricks_container.no_more_bricks then
	  ball = nil
	  platform = nil
	  bricks_container = nil
	  level_counter = level_counter + 1
	  if level_counter > #level_sequence.sequence then
	 love.event.quit()
	  else
	 level_filename = "levels/" .. level_sequence.sequence[ level_counter ]
	 level = require( level_filename )
	 ball = Ball:new( { collider = collider } )
	 platform = Platform:new( { collider = collider } )
	 bricks_container = BricksContainer:new( { level = level,
						   collider = collider } )
	  end
   end
end
```

We also need some updates in love.load() according to this new method.

```lua
function love.load()
   level_counter = 1
   if level_counter > #level_sequence.sequence then
	  love.event.quit()
   end
   level_filename = "levels/" .. level_sequence.sequence[ level_counter ]
   level = require( level_filename )
   collider = HC.new()
   ...
end
```
 
**TODO:**
As a final touch, we can add brick:mousepressed() callback 
to facilitate the process of bricks destruction: on mouseclick it's going
to raise brick.to_destroy flag.

```lua
love:mousepressed()
  bricks_container:mousepressed()
end

bricks_container:mousepressed
end

brick:mousepressed
end
```