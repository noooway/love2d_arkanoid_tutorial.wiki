Until now, I have ignored ball-platform rebound.
This have been done deliberately, since it can be tweaked relatively easy.

Now it is time to deal with it, so that the game becomes more interesting.

First thing to change is to make different direction of the ball on platform collision.
For this, instead of normal_rebound function we will have to implement another method.
Let's call it platform_rebound.

```lua
function Ball:react_on_platform_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:platform_rebound( another_shape, separating_vector )
end
```

As a first attempt, we can ball rebound angle to position, where it hits the platfrom.
If it hits the center, it bounces back perpendicularly to it. 
If it hits the far right edge, it rebound, say, 30 deg to horizontal. 

However, iIt feels unnatural, when the ball moves right and rebounds to the opposite direction in the left without change
in the vertical component. 

Idea is the following: inverse vertical direction and rotate the ball speed on platform collision.
If the ball hits the center of the platform it's speed only changes direction.
If it hits the edge of the platform it's speed is rotated 30 degrees 

```lua
function Ball:platform_rebound( another_shape, separating_vector )
   local big_enough_overlap = 0.5
   local platform_width = another_shape.game_object.width
   local dx, dy = separating_vector.x, separating_vector.y
   if ( math.abs( dx ) > big_enough_overlap ) then
	  -- todo: when platform moves and hits ball with side
	  self:inverse_speed_horizontal()
   end
   if ( math.abs( dy ) > big_enough_overlap ) then
	  self:inverse_speed_vertical()
	  local max_rotation_degrees = 30
	  local ball_center = vector( self.collider_shape:center() ) 
	  local platform_center = vector( another_shape:center() )
	  local separation = ( ball_center - platform_center )
	  local rotation_deg = separation.x / ( platform_width / 2 ) * max_rotation_degrees
	  local rotation_rad = rotation_deg / 180 * math.pi      
	  self.speed:rotate_inplace( rotation_rad )
   end
end


function Ball:inverse_speed_horizontal()
   self.speed = vector( -1 * self.speed.x, self.speed.y )
end

function Ball:inverse_speed_vertical()
   self.speed = vector( self.speed.x, -1 * self.speed.y )
end
```


The idea with speed along centers direction is more suitable for launch from the platform:

```lua
function Ball:launch_from_platform( platform )
   self.stuck_to_platform = false
   local max_angle_from_normal = 30
   local ball_center = vector( self.collisions.shape:center() ) 
   local platform_center = vector( platform.collisions.shape:center() )
   local separation = ( ball_center - platform_center )
   local launch_angle = separation.x / ( platform.width / 2 ) * max_angle_from_normal
   --print( "la", launch_angle )
   local launch_angle_rad = launch_angle / 180 * math.pi      
   local direction = vector( math.sin( launch_angle_rad ),
				 -math.cos( launch_angle_rad ) )
   self.speed = self.platform_launch_speed_magnitude * direction
end
```

Direction is computed based on ball position, magnitude is stored in the Ball class or ball instance. 

```lua
	 local first_launch_magnitude = 350

function Ball:new( o )
   ....
   o.platform_launch_speed_magnitude =
	  o.platform_launch_speed_magnitude or first_launch_magnitude
  .....
end
```


The platform object has to be passes into lauch function:

```lua
function Ball:keyreleased( key, scancode, platform )
   if key == ' ' then
	  self:launch_from_platform( platform )
   end
end

function BallsContainer:keyreleased( key, scancode, platform )
   for _, ball in pairs( self.balls ) do
	  ball:keyreleased( key, scancode, platform )
   end
end

function game:keyreleased( key, code )
   balls_container:keyreleased( key, code, platform )
   ....
end
```


It sometimes happens, that ball starts to move horizontally.
To avoid that, we can make minimum angle rebound on collision with the walls.

```lua
function Ball:react_on_wall_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
   self:min_angle_rebound()
end

function Ball:min_angle_rebound()
   local min_horizontal_rebound_angle = math.rad( 20 )
   local vx, vy = self.speed:unpack()
   local new_vx, new_vy = vx, vy
   rebound_angle = math.abs( math.atan( vy / vx ) )
   if rebound_angle < min_horizontal_rebound_angle then
	  new_vx = common.sign( vx ) * 
	 math.sqrt( vx * vx + vy * vy ) *
	 math.cos( min_horizontal_rebound_angle )
	  new_vy = common.sign( vy ) * 
	 math.sqrt( vx * vx + vy * vy ) *
	 math.sin( min_horizontal_rebound_angle )
   end
   self.speed = vector( new_vx, new_vy )
end
```

One last thing to do is to increase ball speed on collisions. 
A good fit seems to increase speed on each 5th collision. 
So we would require a collision counter.
Поменять 

```lua
function Ball:react_on_wall_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
   self:min_angle_rebound()
   self:increase_collision_counter()
   self:increase_speed_after_collision()
end

function Ball:react_on_brick_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
   self:increase_collision_counter()
   self:increase_speed_after_collision()
end

function Ball:react_on_platform_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:platform_rebound( another_shape, separating_vector )
   self:increase_collision_counter()
   self:increase_speed_after_collision()
end


function Ball:increase_collision_counter()
   self.collision_counter = self.collision_counter + 1 
end

function Ball:increase_speed_after_collision()
   if self.collision_counter % 5 == 0 then
	  self.speed = self.speed * self.collision_speed_multiplier
   end
end
```

I've also increased platform movement speed, so it is a bit more fun to play. 

```lua
function Platform:new( o )
   ...
   o.speed = o.speed or vector( 700, 0 )
   ...
end
```