In this part I want to implement mouse controls for the game. 

We need to make the platform follow the mouse coursor and launch the ball on mouse keypress.

To make platform follow the mouse we can read the coursor position and then move the platform in it's direction.
The first problem is that mouse controls confilct with keyboard. 
We can't move platform to the coursor and make it react on arrow keys simultaneously.
It could be possible to retain keyboard controls if the coursor is outside the game window.
Unfortunately, love doesn't provide an easy way to check it.
Keyboard controls have to be dropped:

```lua
function Platform:update( dt )
   self:follow_mouse( dt )
   self.collider_shape:moveTo( self.position.x + self.width / 2,
				   self.position.y + self.height / 2 )   
end
```

With regard to follow_mouse, an esay way would be to just make the platform move in the 
direction of the coursor:

```lua
function Platform:follow_mouse( dt )
   local x, y = love.mouse.getPosition()
   local tol = 10
   if self.position.x + self.width / 2 + tol < x then
	  self.position.x = self.position.x + self.speed.x * dt
   elseif self.position.x + self.width / 2 - tol > x then
	  self.position.x = self.position.x - self.speed.x * dt
   end
end
```

However, I find it annoying when platform doesn't follow the coursor immediately, but with delay.
Increase of the speed leads to too big shifts at each update.
So we have to just set mouse position to the coursor.

```lua
function Platform:follow_mouse( dt )
   local x, y = love.mouse.getPosition()
   .....
		self.position.x = x - self.width / 2
	end	
```

There are a couple of minor problems though.
First: If the coursor is beyond the right wall, platform will follow. 
To deal with it, some checks are necessary.

```lua
function Platform:follow_mouse( dt )
   local x, y = love.mouse.getPosition()
   local left_wall_plus_half_platform = 34 + self.width / 2
   local right_border_minus_half_platform = 576 - self.width / 2
   if ( x > left_wall_plus_half_platform and
	x < right_border_minus_half_platform ) then
	  self.position.x = x - self.width / 2
   elseif x < left_wall_plus_half_platform then
	  self.position.x = left_wall_plus_half_platform - self.width / 2
   elseif x > right_border_minus_half_platform then
	  self.position.x = right_border_minus_half_platform - self.width / 2
   end
end
```

Second: the platform moves to the coursor immediately.
It allows cheating: pause the game, position the coursor, continue. 
But I just ignore it.

Let's also add appropriate callback to launch the ball on mouse press.

```lua
function game:mousereleased( x, y, button, istouch )
   balls_container:mousereleased( x, y, button, istouch, platform )
end

function BallsContainer:mousereleased( x, y, button, istouch, platform )
   if button == 'l' then
	  local stuck = {}
	  for key, ball in pairs( self.balls ) do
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