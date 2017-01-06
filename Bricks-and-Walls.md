In this part I'm going to ... *several bricks and walls*.

*fig*.

First thing to notice:
```lua
function ball.update( dt )
   ball.position_x = ball.position_x + ball.speed_x * dt
   ball.position_y = ball.position_y + ball.speed_y * dt   
end

function ball.draw()
   local segments_in_circle = 16
   love.graphics.circle( 'line',
			 ball.position_x,
			 ball.position_y,
			 ball.radius,
			 segments_in_circle )   
end
```
Same with the platform.

With bricks situation is more complicated. 
First of all, there are going to be several of them.
I remove `brick` table from the previous part and replace it with `bricks`, where I'm going to store all
the relevant information.
```lua
local bricks = {}
.....
bricks.brick_width = 50
bricks.brick_height = 30
.....
bricks.current_level_bricks = {}
```

I'm going to represent each single brick as a table with `position_x`, `position_y`, `width` and `height` fields.
The constructor for such an object:
```lua
function bricks.new_brick( position_x, position_y, width, height )
   return( { position_x = position_x,
	     position_y = position_y,
	     width = width or bricks.brick_width,
	     height = height or bricks.brick_height } )
end
```

Each single brick can be drawn with the following function:
```lua
function bricks.draw_brick( single_brick )
   love.graphics.rectangle( 'line',
			    single_brick.position_x,
			    single_brick.position_y,
			    single_brick.width,
			    single_brick.height )   
end
```
The `update` is still empty
```lua
function bricks.update_brick( single_brick )   
end
```

