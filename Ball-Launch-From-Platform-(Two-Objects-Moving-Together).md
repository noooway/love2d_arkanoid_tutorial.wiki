One more bonus I want to add now is glue bonus, which makes ball stick to the platform. 
In order to add it, we need to deal with ball launch from the platform. 
Also, traditionally level is started with ball glued to platform and launched on key press. 
In this part, we are going to deal with such behaviour. 

At first sight, to glue the ball, we just need to set its velocity tozero and then make it react on key presses similarly to the platform. 
However, with such approach, when the ball is glued and the platform is pressed against the wall, the ball will slide over the platform. 
I want traditional mechanics, where ball doesn't move. 
In order to do this, we can fix a distance between the centers of the ball and the platform. 
When platform moves, we update ball position relatively to the platform. 
So, in the Ball class we need a stuck_to_platform flag and a separation_from_platform_center distance. 
Level is started with ball stuck to platform. 
So we need an initial displacement, which is set as default for platform-ball distance. 
Default value for flag is true.

```lua 
local platform_starting_x_pos = 500
local platform_starting_y_pos = 500
local platform_height = 16
local ball_x_shift = 28

function Ball:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "ball"
   o.radius = o.radius or ball_tile_width / 2
   if o.stuck_to_platform == nil then
	  o.stuck_to_platform = true
   end
   o.separation_from_platform_center = o.separation_from_platform_center or
	  vector( -ball_x_shift,
		  (-1) * platform_height / 2 - o.radius - 1 )
   o.position = o.position or
	  vector( platform_starting_x_pos + o.separation_from_platform_center.x,
		  platform_starting_y_pos + o.separation_from_platform_center.y )
   o.speed = o.speed or vector( 0, 0 )
   o.collider = o.collider or {}
   o.collider_shape = o.collider:circle( o.position.x,
					 o.position.y,
					 o.radius )
   o.collider_shape.game_object = o
   o.quad = o.quad or love.graphics.newQuad( x_tile_pos, y_tile_pos,
						 ball_tile_width, ball_tile_height,
						 tileset_width, tileset_height )
   return o
end
```

In fact, there is no need to worry about the initial platform coordinates, since the ball
will be positioned relative to platform center automatically on first call to update method. 

In ball.update we need to insert check of the stuck_to_platform flag. 
If it is on, we need to set ball position relative to platform position. 
Unfortunately, to do this, we also have to pass platform coordinates to ball.update. 
There is no way to avoid this, unfortunately. 
It is easier to pass whole platform object alltogether instead of just coordinates.

```lua 
function Ball:update( dt, platform )
   self.position = self.position + self.speed * dt
   if self.stuck_to_platform then
	  self:follow_platform( platform )
   end
   self.collider_shape:moveTo( self.position:unpack() )
end

function Ball:follow_platform( platform )   
   local platform_center = vector( platform.position.x + platform.width / 2,
				   platform.position.y + platform.height / 2 )
   self.position = platform_center + self.separation_from_platform_center
end
```


This change also has to propogate to BallsContainer:update method. 

```lua 
function BallsContainer:update( dt, platform )
   for _, ball in pairs( self.balls ) do
	  ball:update( dt, platform )
   end   
end
```
 

In the update callback of the game gamestate we need to pass the platform to balls_container update. 
(Also make sure that platform is updated before the ball.) 

```lua 
function game:update( dt )
   platform:update( dt )
   balls_container:update( dt, platform )
   bricks_container:update( dt )
   bonuses_container:update( dt )
   walls_container:update( dt )
   resolve_collisions( dt )
   switch_to_next_level()
end
```


Finally, we have to launch the ball on key press. 
This function just drops stuck_to_platform flag and sets nonzero velocity to the ball. 
Initial velocity have to be stored in the Ball class. 
For now, we can simply insert a keypress callback in the Ball class, but we'll have to modify this arrangement in the next part.

```lua 
local first_launch_velocity_x = -300
local first_launch_velocity_y = -300


function Ball:keyreleased( key, scancode )
   if key == ' ' then
	  self:launch_from_platform()
   end
end


function Ball:launch_from_platform()
   self.stuck_to_platform = false
   self.speed = vector( first_launch_velocity_x, first_launch_velocity_y )
end
```

This change propogates to BallContainer and game: appropriate callbacks are necessary in these modules 

```lua 
function BallsContainer:keyreleased( key, scancode )
   for _, ball in pairs( self.balls ) do
	  ball:keyreleased( key, scancode )
   end
end


function game:keyreleased( key, code )
   balls_container:keyreleased( key, code )
   if key == 'escape' then      
	  Gamestate.switch( gamepaused,
			{ level_sequence = level_sequence,
			  level_counter = level_counter,
			  level = level,
			  collider = collider,
			  balls_container = balls_container,
			  platform = platform,
			  walls_container = walls_container,
			  bricks_container = bricks_container,
			  bonuses_container = bonuses_container } )
   end
end
```

Care should be taken regarding  add-new-ball bonus. 
Default value for stuck_to_platform flag is true, so in ball constructor for this bonus we explicitly have to set it to false. 

```lua 
function BallsContainer:react_on_add_new_ball_bonus()
   local first_ball = self.balls[1]
   local new_ball_properties = { position = first_ball.position,
				 speed = first_ball.speed:rotated( math.pi / 4 ),
				 collider = first_ball.collider,
				 stuck_to_platform = false }
   self:add_ball( new_ball_properties )
end
```

The ball still shifts slightly, when the platform is pressed against the wall, but I'll just ignore that.
