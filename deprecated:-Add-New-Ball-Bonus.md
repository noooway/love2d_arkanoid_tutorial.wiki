It this part mechanics for add new ball bonus is described.
That would requires some attention to details. 
At first it seems that we can just call the Ball constructor in resolve_collision. 
The problem is, that we would have to store somewhere the reference to this newly created ball.
Therefore, we'll need BallsContainer class. 
Hopefully it similar to the WallsContainer and BonusesContainer. 

```lua
local Ball = require "Ball"
local vector = require "vector"
local love = love
local setmetatable = setmetatable
local table = table
local pairs = pairs
local math = math

local BallsContainer = {}

if setfenv then
   setfenv(1, BallsContainer) -- for 5.1
else
   _ENV = BallsContainer -- for 5.2
end

function BallsContainer:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "balls_container"   
   o.balls = o.balls or {}
   o.collider = o.collider or {}
   table.insert( o.balls, Ball:new( { collider = o.collider } ) )  --(*1)
   return o
end

function BallsContainer:update( dt )
   for i, ball in pairs( self.balls ) do
	  ball:update( dt )
   end   
end

function BallsContainer:draw()
   for _, ball in pairs( self.balls ) do
	  ball:draw()
   end   
end

function BallsContainer:add_ball( new_ball_properties )
   local new_ball = Ball:new( new_ball_properties )
   table.insert( self.balls, new_ball )
end

....

return BallsContainer
```

(*1) Note, that by default, we have at least one ball.


Since accelerate and decelerate bonus affect all balls, we have to iterate and apply
it to each ball, and to define appropriate methods:

```lua
function BallsContainer:react_on_slow_down_bonus()
   for _, ball in pairs( self.balls ) do
	  ball:react_on_slow_down_bonus()
   end
end

function BallsContainer:react_on_accelerate_bonus()
   for _, ball in pairs( self.balls ) do
	  ball:react_on_accelerate_bonus()
   end
end
```


Appropriate changes in game.lua also have to be made. 
Basically, we have to replace each occurence of the ball with ballscontainer.
Except in the resolve_collision, where we need to iterate over each ball

```lua
local Platform = require "Platform"
local BallsContainer = require "BallsContainer"
local BricksContainer = require "BricksContainer"
....
   platform = args.platform or Platform:new( { collider = collider } )
   balls_container = args.balls_container or
	  BallsContainer:new( { collider = collider } )
   bonuses_container = args.bonuses_container or
	  BonusesContainer:new( { collider = collider } )
....
   platform:update( dt )
   balls_container:update( dt )
   bricks_container:update( dt )
....
   platform:draw()
   balls_container:draw()
   bricks_container:draw()
....
	 local picked_bonus = another_shape.game_object
	 if picked_bonus:is_slowdown() then
		balls_container:react_on_slow_down_bonus()
	 elseif picked_bonus:is_accelerate() then
		balls_container:react_on_accelerate_bonus()
	 elseif picked_bonus:is_increase() then
....
			  collider = collider,
			  balls_container = balls_container,
			  platform = platform,
....
   collider = nil
   balls_container = nil
   platform = nil

 

   for _, ball in pairs( balls_container.balls ) do
      local collisions = collider:collisions( ball.collider_shape )
      for another_shape, separating_vector in pairs( collisions ) do
	 if another_shape.game_object.name == "wall" then
	    ball:react_on_wall_collision( another_shape, separating_vector )
	 elseif another_shape.game_object.name == "platform" then
	    ball:react_on_platform_collision( another_shape, separating_vector )
	 elseif another_shape.game_object.name == "brick" then
	    ball:react_on_brick_collision( another_shape, separating_vector )
	    another_shape.game_object:react_on_ball_collision(
	       ball.collider_shape,
	       (-1) * vector( separating_vector.x, separating_vector.y )  )
	 end
      end
   end
```


Finally, we need to add 'add-new-ball' bonus.
First, we have to put it resolve_collision.

```lua
	 elseif picked_bonus:is_add_new_ball() then
	    balls_container:react_on_add_new_ball_bonus()
	 end
```

And define appropriate type-recognition method:

```lua
function Bonus:is_add_new_ball()
   local col = self.bonustype % 10
   return ( col == 4 )
end
```


When bonus is picked, we want to produce a new ball.
It is going to appear at the same position as one of the existing balls, but its speed is going to be oriented in different direction.
I'll use the first ball in the list as a reference.
So, in new ball constructor we pass position of the first ball in BallsContainer and it's rotated speed.

```lua
function BallsContainer:react_on_add_new_ball_bonus()
   local first_ball = self.balls[1]
   local new_ball_properties = { position = first_ball.position,
				 speed = first_ball.speed:rotated( math.pi / 4 ),
				 collider = first_ball.collider }
   self:add_ball( new_ball_properties )
end
```