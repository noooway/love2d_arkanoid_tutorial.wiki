This part shows, how much work it actually takes to add some minor game feature.
Do not waste your time on details, until you get the big picture right.

With mechanics for ball sticking to platform in place, we can implement the glued bonus.

When this bonus is picked, platform becomes sticky and each ball sticks to it and released on keypress. 

Each ball has to know, wheather the platform is sticky or not.
So we need a sticky flag in the platform. By default it is off.

```lua
function Platform:new( o )
.....
self.sticky = o.sticky or false
end
```
	
It is turned on when glued bonus is picked.

```lua
function Platform:react_on_glue_bonus()
   self.sticky = true
   ....
end
```
	
On ball-platform collision we need to check this flag and raise flag stuck-to-platform in the ball if 
the platform is sticky. We also have to memorize the magnitude of the ball speed, the distance between 
the platform and ball centers and set balls velocity to zero, 

```lua
function Ball:react_on_platform_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   if not another_shape.game_object.sticky then
	  self:platform_rebound( another_shape, separating_vector )
   else
	  self.stuck_to_platform = true
	  self.platform_launch_speed_magnitude = self.speed:len()
	  self.speed = vector( 0, 0 )
	  local platform_center = vector( another_shape:center() )
	  local ball_center = vector( self.collider_shape:center() )
	  self.separation_from_platform_center = ball_center - platform_center
   end
   self:increase_collision_counter()
   self:increase_speed_after_collision()
end
```

Now the ball will move with the platform.

We also have to change graphical representation of the platform. It means we have to change the quad on bonus pick.
We have 3 sizes of the platform, so we need 3 glued platform tiles.
Quad in tileset are arranged in such a way, that we need to add platfrom_sticky_x_pos_shift to tile x position, to
get the right quad.

```lua
function Platform:react_on_glue_bonus()
   self.sticky = true
   if self.size == "small" then
	  self.quad = love.graphics.newQuad(
	 platform_small_tile_x_pos + platfrom_sticky_x_pos_shift,
	 platform_small_tile_y_pos,
	 platform_small_tile_width,
	 platform_small_tile_height,
	 tileset_width, tileset_height )
   elseif self.size == "norm" then
	  self.quad = love.graphics.newQuad(
	 platform_norm_tile_x_pos + platfrom_sticky_x_pos_shift,
	 platform_norm_tile_y_pos,
	 platform_norm_tile_width,
	 platform_norm_tile_height,
	 tileset_width, tileset_height )
   elseif self.size == "large" then
	  self.quad = love.graphics.newQuad(
	 platform_large_tile_x_pos + platfrom_sticky_x_pos_shift,
	 platform_large_tile_y_pos,
	 platform_large_tile_width,
	 platform_large_tile_height,
	 tileset_width, tileset_height )
   end   
end
```

Also we have to think on how to exit from this bonus state.
Lets say, we want to end this bonus on each new bonus pickup.
We need an appropriate function that is going to drop sticky flag in the platform, 
and return its quad to normal. Also we can launch all the balls from the platform.
Since it is a universal reaction on any bonus, we can put it in resolve_collision function.
While we are here, it is also good time to add reaction on glued bonus.

```lua
	function resolve_collisions( dt )
	   -- Platform
	   local collisions = collider:collisions( platform.collider_shape )
	   for another_shape, separating_vector in pairs( collisions ) do
				  .....
		  elseif another_shape.game_object.name == "bonus" then
		 local picked_bonus = another_shape.game_object
		 if platform.sticky and ( not picked_bonus:is_glue() ) then
			platform:make_nonsticky()
			balls_container:launch_all_stuck_balls( platform )
		 end
		 if picked_bonus:is_slowdown() then
			balls_container:react_on_slow_down_bonus()
					  ......
		 elseif picked_bonus:is_glue() then
			platform:react_on_glue_bonus()
		 end
					 ..... 
	   end
	end


function Platform:make_nonsticky()
   self.sticky = false
   if self.size == "small" then
	  self.quad = love.graphics.newQuad(
	 platform_small_tile_x_pos,
	 platform_small_tile_y_pos,
	 platform_small_tile_width,
	 platform_small_tile_height,
	 tileset_width, tileset_height )
   elseif self.size == "norm" then
	  self.quad = love.graphics.newQuad(
	 platform_norm_tile_x_pos,
	 platform_norm_tile_y_pos,
	 platform_norm_tile_width,
	 platform_norm_tile_height,
	 tileset_width, tileset_height )
   elseif self.size == "large" then
	  self.quad = love.graphics.newQuad(
	 platform_large_tile_x_pos,
	 platform_large_tile_y_pos,
	 platform_large_tile_width,
	 platform_large_tile_height,
	 tileset_width, tileset_height )
   end      
end


function BallsContainer:launch_all_stuck_balls( platform )
   for i, ball in pairs( self.balls ) do
	  if ball.stuck_to_platform then
	 ball:launch_from_platform( platform )
	  end
   end
end
```

	
Btw, we need appropriate type-recognition function in Bonus:

```lua
function Bonus:is_glue()
   local col = self.bonustype % 10
   return ( col == 2 )
end
```

### releasing balls one by one.

Another thing we can add is to release glued balls one by one and not all of them simultaneously. 
First we need to delete keypress callback from the ball class and then make some adjustments in the ballcontainer keypress.

To release balls one by one we need to iterate over all of the balls and release the first that is glued, then break the iteration.

```lua
function BallsContainer:keyreleased( key, scancode, platform )
   if key == ' ' then
	  local stuck = {}
	  for _, ball in pairs( self.balls ) do
	 if ball.stuck_to_platform then
		table.insert( stuck, ball )
	 end
	 if #stuck > 0 then
		stuck[1]:launch_from_platform( platform )
	 end
	  end
   end
end
```

