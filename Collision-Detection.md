Next step is to deal with collisions.
Collision happens when two objects overlap.
First it necessary to detect an overlap, then to react on it, i.e. to resolve the collision.
In this part - detection.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/1-03.png" width="500"/>
</p>

I'm going to store all collision-related functions in a special table:
```lua
local collisions = {}
```

Collision have to be detected each frame.
In the `update`:
```lua
function love.update( dt )
   .....
   collisions.resolve_collisions()
end
```

There are 4 types of collisions:
```lua
function collisions.resolve_collisions()
   collisions.ball_platform_collision( ball, platform )
   collisions.ball_walls_collision( ball, walls )
   collisions.ball_bricks_collision( ball, bricks )
   collisions.platform_walls_collision( platform, walls )
end
```

I'm going to describe only ball-platform collision.
The rest is mostly similar.
For simplicity, I'm going to approximate the ball by an axis-aligned square.
This significantly simplifies collision detection and collision resolution. 
All 4 types of collisions can be treated as collisions of rectangles.

It is convenient to have a helper function that detects an overlap of
2 rectangles. Suppose there are two rectangles - `a` and `b` - represented 
by tables with fields `x`,`y`,`width` and `height`. 
We can detect an overlap with
```lua
function collisions.check_rectangles_overlap( a, b )
   local overlap = false
   if not( a.x + a.width < b.x  or b.x + b.width < a.x  or
	   a.y + a.height < b.y or b.y + b.height < a.y ) then
      overlap = true
   end
   return overlap
end
```

`collisions.check_rectangles_overlap`  expects two tables with fields .... .
However, our game objects have different representation.
We need to prepare the `a` and `b` rectangles.
Then we check an overlap and print a message in the console.
```lua
function collisions.ball_platform_collision( ball, platform )
   local overlap
   local a = { x = platform.position_x,
	       y = platform.position_y,
	       width = platform.width,
	       height = platform.height }
   local b = { x = ball.position_x - ball.radius,
	       y = ball.position_y - ball.radius,
	       width = 2 * ball.radius,
	       height = 2 * ball.radius }
   if collisions.check_rectangles_overlap( a, b ) then
      print( "ball-platform collision" )
   end      
end
```

The ball-walls and ball-bricks collision are dealt with in a same fashion.
The only difference is that it is necessary to iterate over all bricks and all walls.
```lua
function collisions.ball_bricks_collision( ball, bricks )
   local b = { x = ball.position_x - ball.radius,
	       y = ball.position_y - ball.radius,
	       width = 2 * ball.radius,
	       height = 2 * ball.radius }
   for i, brick in pairs( bricks.current_level_bricks ) do   
      local a = { x = brick.position_x,
		  y = brick.position_y,
		  width = brick.width,
		  height = brick.height }
      if collisions.check_rectangles_overlap( a, b ) then
	 print( "ball-brick collision" )
      end
   end
end
```

I've also added the `love.keyreleased` callback to exit on `Esc` key.
```lua
function love.keyreleased( key, code )
   if  key == 'escape' then
      love.event.quit()
   end    
end
```