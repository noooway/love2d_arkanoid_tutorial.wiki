Ok, next step is to add some diversity into the game and add bonuses. 
It falls down with constant velocity. 
If we catch it with the platfom, i.e. on bonus-platform collision, bonus effect is applied. 
A bonus is an object that is spawned on destruction of a brick. 

There are several problems we have to solve. 
First, we need a special class for Bonuses and for BonusContainer (since there can be more than one bonus simultaniously). 
Second, we need to resolve collisions properly, so that bonus effects are applied correctly. 
Finally, we need to attach bonus, that is going to be spawned on brick destruction, to bricks. 

Lets start from Bonus class.
It is a mix between the Ball and the Brick classes. 
This is similar to Ball class. 
It is basically similar to Brick. 
Unlike brick, it has nonzero velocity in vertical (y) direction. 
Another difference is that it is spherical and not rectangular. 

Finally, we'll need an appropriate tileset. 
I'm goint to arrange all Bonuses in one row in a tileset.
In such arrangement, we can index them with a sigle digit.
However, I'll continue to use two-digit indexing from Brick tileset. 

Taking this into account, we can define Bonus class.

```lua 
local vector = require "vector"
local love = love
local setmetatable = setmetatable
local math = math
local print = print

local Bonus = {}

if setfenv then
   setfenv(1, Bonus) -- for 5.1
else
   _ENV = Bonus -- for 5.2
end

image = love.graphics.newImage( "img/800x600/bonuses.png" )
bonus_tile_width = 64
bonus_tile_height = 32
local tileset_width = 512
local tileset_height = 32

function Bonus:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "bonus"
   o.position = o.position or vector( 100, 100 )
   o.radius = o.radius or 14
   o.speed = o.speed or vector( 0, 100 )
   o.bonustype = o.bonustype or 11
   o.collider = o.collider or {}
   o.collider_shape = o.collider:circle( o.position.x,
					 o.position.y,
					 o.radius )
   o.collider_shape.game_object = o
   o.to_destroy = o.to_destroy or false
   if o.bonustype then
	  o.quad = o:bonustype_to_quad()
   else
	  o.quad = nil
   end
   return o
end

function Bonus:update( dt )
   self.position = self.position + self.speed * dt
   self.collider_shape:moveTo( self.position:unpack() )
end

function Bonus:draw()
   if self.quad then
	  love.graphics.draw( self.image,
			  self.quad, 
			  self.position.x - bonus_tile_width / 2,
			  self.position.y - bonus_tile_height / 2 )
   end
end

function Bonus:bonustype_to_quad()
   if self.bonustype == nil or
	  self.bonustype <= 10  or
	  self.bonustype >=20 then
	 return nil
   end
   local row = math.floor( self.bonustype / 10 )
   local col = self.bonustype % 10
   local x_pos = bonus_tile_width * ( col - 1 )
   local y_pos = bonus_tile_height * ( row - 1 )
   return love.graphics.newQuad( x_pos, y_pos,
								 bonus_tile_width, bonus_tile_height,
								 tileset_width, tileset_height )
end
	  
return Bonus
```

(Comments:1 -tileset, 2-y-speed and update, 3-spherical instead of rect.) 

BonusContainer class can be remade from WallsContaner. 
We would also require add_bonus method.

```lua 
local Bonus = require "Bonus"
local vector = require "vector"
local love = love
local setmetatable = setmetatable
local table = table
local pairs = pairs

local BonusesContainer = {}

if setfenv then
   setfenv(1, BonusesContainer) -- for 5.1
else
   _ENV = BonusesContainer -- for 5.2
end

function BonusesContainer:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "bonuses_container"   
   o.bonuses = o.bonuses or {}
   o.collider = o.collider or {}
   return o
end

function BonusesContainer:update( dt )
   for _, bonus in pairs( self.bonuses ) do
	  bonus:update( dt ) 
   end   
end

function BonusesContainer:draw()
   for _, bonus in pairs( self.bonuses ) do
	  bonus:draw()
   end   
end

38 function BonusesContainer:add_bonus( new_bonus_properties )
 39    local new_bonus = Bonus:new( new_bonus_properties )
 40    table.insert( self.bonuses, new_bonus )
 41 end

return BonusesContainer
```

We need to add bonuses_container to game gamestate.
It appears at the same places as BricksContainer.

```lua 
...
local WallsContainer = require "WallsContainer"
local BonusesContainer = require "BonusesContainer"
local HC = require "HC"
...
   bonuses_container = args.bonuses_container or
	  BonusesContainer:new( { collider = collider } )
...
bonuses_container:update( dt )
...
bonuses_container:draw()
	 ...
	 Gamestate.switch( gamepaused,
			{ level_sequence = level_sequence,
			  level_counter = level_counter,
			  level = level,
			  collider = collider,
			  ball = ball,
			  platform = platform,
			  walls_container = walls_container,
			  bricks_container = bricks_container,
			  bonuses_container = bonuses_container } )
	  ...
	 bonuses_container = nil
	 ...
```

Now lets deal with spawn of bonus on brick destruction. 
General idea is following: make a map, identical in size to bricks map, which is going to store bonus type. 
Read it. 
If bonus occupies same place as brick, create bonus when brick is destroyed. 

We need to somehow connect bonus type to the brick.
Simplest way to do this is to insert bonus type to spawn as appropriate field in brick type. 
An alternative approach is to just read map of bonuses and to query it with special function on each brick destruction event. 
Second way is a bit cleaner in terms of separation of the Brick and the Bonus classes. 
First one is simpler. 
I'll use the first approach. 

We need an appropriate field inside the Brick class. 

```lua 
       o.bricktype = o.bricktype or 11
   o.bonustype = o.bonustype or nil
   o.collider = o.collider or {}
```


Ok, First step is to read map of bonuses. 
This is done similary to reading of bricks map. 
We need bonuses field in the level description:

```lua 
bonuses = {
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {17, 11, 12, 13, 14, 15, 16, 18},
   {17, 11, 12, 13, 14, 15, 16, 18},
   {17, 11, 12, 13, 14, 15, 16, 18},
   {17, 11, 12, 13, 14, 15, 16, 18},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
}
```



Next, we need to pass bonustype to brick type. 
This is done in constructor call of Brick. 

```lua 
function BricksContainer:construct_from_level()
   for row = 1, self.rows do
	  local new_row = {}
	  for col = 1, self.columns do
	 local bricktype = self.level.bricks[row][col]
	 local bonustype = self.level.bonuses[row][col]
	 if bricktype ~= 0 then
		local new_brick_position = self.top_left_position +
		   vector(
		  ( col - 1 ) *
			 ( self.brick_width + self.horizontal_distance ),
		  ( row - 1 ) *
			 ( self.brick_height + self.vertical_distance ) )
		local new_brick = Brick:new{
		   width = self.brick_width,
		   height = self.brick_height,
		   position = new_brick_position,
		   bricktype = bricktype,
		   bonustype = bonustype,
		   collider = self.collider
		}
		new_row[ col ] = new_brick
	 end
	  end
	  self.bricks[ row ] = new_row
   end   
end
```


Finally, we need to spawn bonus on destruction of the brick. 
This is can be done just after brick destruction, by call to bonus constructor.
However, there is one complication. 
We need to add bonus to bonuscontainer. 
Therefore, we first nred to pass bonuscontainer onto brickscontainer, secondly, we need to add bonus to this contaoner. 

```lua 
   o.level = o.level or nil
   o.bonuses_container = o.bonuses_container or nil
   o.collider = o.collider or {}
```

Note that we have to place bonuses_container creation before the bricks_container.

```lua 
   bricks_container = args.bricks_container or
      BricksContainer:new( { level = level,
			     collider = collider,
			     bonuses_container = bonuses_container } )
...

function BricksContainer:update( dt )
   for i, brick_row in pairs( self.bricks ) do
	  for j, brick in pairs( brick_row ) do
	 brick:update( dt )
	 if brick.to_destroy then
97         local new_bonus_properties =
 98            { bonustype = brick.bonustype,
 99          position = brick.position +
100             vector( brick.width / 2, brick.height / 2 ),
101          collider = brick.collider }
102         self.bonuses_container:add_bonus( new_bonus_properties )
		brick.collider:remove( brick.collider_shape )
		self.bricks[i][j] = nil
	 end
	  end
   end
   self:check_if_no_more_bricks()
end
```

Since bonus constructor is called, we also need 

This should be enough to spawn bonuses.
