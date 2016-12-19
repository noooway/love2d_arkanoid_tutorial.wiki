The next thing I want to show is how to load levels from external files and how to switch between the levels.

A common situation is to have a separate file for each level or each distinct location in your game.
I'm also going to use such structure.
Files with the level descriptions will be kept at the `levels` folder.

For testing purposes, 3 levels are enough. 
Levels in arkanoid are composed of different arrangements of bricks. 
Apart from position, bricks also can differ in type (say, have different color ).

Immediately, the question arises, which format to choose to store this information in a level-file.
For a large game, most probably you are going to use a separate tool for level design, for example, [Tiled](http://www.mapeditor.org/) map editor. An output of such tool is usually an *.xml or some other text file.
To load it, it is necessary either to write a parser or to use an external library. 
In our case, there is no need for such complications and I'm going to use Lua syntax to describe level files.

When writing a constructor for BricksContainer
class, we have identified parameters necessary to
specify a brick arrangement. They are
top left postion of the top left brick,
width and height of each brick and horizontal
and vertical displacement.
Using these parameters, we produce an
2d array of bricks stored in the .bricks field
of BricksContainer object. We didn't have type
of the brick since we have assumed they are the same.
But we obviously need to add one. 

So, it is natural to store it a level file a 2d table,
telling us, wheather or not we should create a brick on a certain position,
and which type it should have. 

It is possible to write each level-file as a separate Lua module.
However, it is considered a good practice to avoid any code in level files, preferably making them data-only.
Here is an example of 01.lua file:

```lua
local level = {}

if setfenv then
   setfenv(1, level) -- for 5.1
else
   _ENV = level -- for 5.2
end

name = "first" 

bricks = {
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
   {3, 3, 3, 3, 3, 3, 3, 3, 3, 3},
   {2, 2, 2, 2, 2, 2, 2, 2, 2, 2},
   {1, 1, 1, 1, 1, 1, 1, 1, 1, 1},
}

return level
```

0 zero in this table means that there is no brick,
and 1 - that we shoul place a brick of type 1 here,
2 and 3 are also different types of the brick.

We need to add bricktype as a field to the Brick class.

```lua
function Brick:new( o )
   ...
   o.height = o.height or 30
   o.bricktype = o.bricktype or 1
   ...
   return o
end
```


Our next step is to

We need to load level file somewhere.
A natural place is love.load callback.
After loading, we need to pass it to bricks container constructor.

```lua
function love.load()
   level = require "levels/01"
   collider = HC.new()
   ...
   bricks_container = BricksContainer:new( { level = level,
   		      			     collider = collider } )
   ...
end
```

and record it in appropriate field

```lua
function BricksContainer:new( o )
   ...
   o.bricks = o.bricks or {}
   o.level = o.level or nil
   o.collider = o.collider or {}
   ...
end
```

Now, if level-module was not specified, we use default construction
procedure. In the opposite case, we construct from
the level module.

```lua
function BricksContainer:new( o )
   ...
   o.brick_height = o.brick_height or 30
   if not o.level then
	  o:default_level_construction_procedure()
   else
	  o:construct_from_level()
   end
   return o
end
```

Default procedure doesn't change much from previous versions:

```lua
function BricksContainer:default_level_construction_procedure()
   for row = 1, self.rows do
      local new_row = {}
      for col = 1, self.columns do	 
	 local new_brick_position = self.top_left_position +
	    vector(
	       ( col - 1 ) * ( self.brick_width + self.horizontal_distance ),
	       ( row - 1 ) * ( self.brick_height + self.vertical_distance ) )
	 local new_brick = Brick:new{
	    width = self.brick_width,
	    height = self.brick_height,
	    position = new_brick_position,
	    collider = self.collider
	 }
	 new_row[ col ] = new_brick
      end
      self.bricks[ row ] = new_row
   end   
end
```

Construct from level should take into account specified type
of the brick. If it is nonzero, it assigns it to the
newly created brick, if it is zero, it doesn't create
brick at all.

To add a bit of diversity, we can make Brick:draw() function
display various brick types a bit differently.
Let's say, that bricks of type 1 will be in red,
2 - green, and 3 - blue.

```lua
function Brick:draw()
   love.graphics.rectangle( 'line',
				self.position.x,
				self.position.y,
				self.width,
				self.height )
   local r, g, b, a = love.graphics.getColor( )
   if self.bricktype == 1 then
	  love.graphics.setColor( 255, 0, 0, 100 )
   elseif self.bricktype == 2 then
	  love.graphics.setColor( 0, 255, 0, 100 )
   elseif self.bricktype == 3 then
	  love.graphics.setColor( 0, 0, 255, 100 )
   else 
	  love.graphics.setColor( 255, 255, 255, 100 ) 
   end	 
   self.collider_shape:draw( 'fill' )
   love.graphics.setColor( r, g, b, a )
end
```