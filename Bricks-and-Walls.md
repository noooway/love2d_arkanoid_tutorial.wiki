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

In ark. bricks are arranged in 2d-pattern.
We need rows and columns.
```lua
bricks.rows = 8
bricks.columns = 11
```
All the bricks are going to be stored in the `bricks.current_level_bricks` table, which is initially empty.

To construct the level:
```lua
function bricks.construct_level()
   for row = 1, bricks.rows do
      for col = 1, bricks.columns do
	 local new_brick_position_x = bricks.top_left_position_x +
	    ( col - 1 ) *
	    ( bricks.brick_width + bricks.horizontal_distance )
	 local new_brick_position_y = bricks.top_left_position_y +
	    ( row - 1 ) *
	    ( bricks.brick_height + bricks.vertical_distance )
	 local new_brick = bricks.new_brick( new_brick_position_x,
					     new_brick_position_y )
	 table.insert( bricks.current_level_bricks, new_brick )
      end      
   end   
end
```

We display each brick by iterating over `.....` and calling the drawing function for each single brick.
```
function bricks.draw()
   for _, brick in pairs( bricks.current_level_bricks ) do
      bricks.draw_brick( brick )
   end
end
```
The `update` is empty.

Same with `walls`.
Except for single-wall-new and walls-constructor:
```lua
function walls.new_wall( position_x, position_y, width, height )
   return( { position_x = position_x,
	     position_y = position_y,
	     width = width,
	     height = height } )
end
```

```lua
function walls.construct_walls()
   local left_wall = walls.new_wall(
      0,
      0,
      walls.wall_thickness,
      love.graphics.getHeight()
   )
   local right_wall = walls.new_wall(
      love.graphics.getWidth() - walls.wall_thickness,
      0,
      walls.wall_thickness,
      love.graphics.getHeight()
   )
   local top_wall = walls.new_wall(
      0,
      0,
      love.graphics.getWidth(),
      walls.wall_thickness
   )
   local bottom_wall = walls.new_wall(
      0,
      love.graphics.getHeight() - walls.wall_thickness,
      love.graphics.getWidth(),
      walls.wall_thickness
   ) 
   walls.current_level_walls["left"] = left_wall
   walls.current_level_walls["right"] = right_wall
   walls.current_level_walls["top"] = top_wall
   walls.current_level_walls["bottom"] = bottom_wall
end
```

We need to place constructors in `love.load`:
```lua
function love.load()
   bricks.construct_level()
   walls.construct_walls()
end
```

`love.update` and `love.draw` functions now look like:
```lua
function love.update( dt )
   ball.update( dt )
   platform.update( dt )
   bricks.update( dt )
   walls.update( dt )
end
 
function love.draw()
   ball.draw()
   platform.draw()
   bricks.draw()
   walls.draw()
end
```