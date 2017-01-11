In this part I'm going to add an array of the bricks and the walls on the sides of the screen.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/1-02.png" width="500"/>
</p>

First thing to notice, is that `love.update` and `love.draw` functions from the previous
part can be split into several functions, corresponding to update and draw of independent 
game objects:
```lua
function love.update( dt )
   ball.update( dt )
   platform.update( dt )
   .....
end
 
function love.draw()
   ball.draw()
   platform.draw()
   .....
end
```

The `ball.update` and `ball.draw` are defined as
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
The functions for the platform are similar.

With bricks the situation is more complicated. 
First of all, there are going to be several of them, each with it's own characteristics.
I replace the `brick` table from the previous part with a different one - `bricks`, 
where I'm going to store all the relevant information.
```lua
local bricks = {}
.....
bricks.brick_width = 50
bricks.brick_height = 30
```

The bricks themselves are going to be stored in the `bricks.current_level_bricks` table, which will be populated on level construction.
```lua
bricks.current_level_bricks = {}
```

Each single brick is represented as a table with `position_x`, `position_y`, `width` and `height` fields.
I define a special function `bricks.new_brick` to construct such objects:
```lua
function bricks.new_brick( position_x, position_y, width, height )
   return( { position_x = position_x,
             position_y = position_y,
             width = width or bricks.brick_width,
             height = height or bricks.brick_height } )
end
```
(\*1): If `width` is supplied as an argument to the `bricks.new_brick` call, than that value is used; otherwise 
the default one `bricks.brick_width` is used.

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

As before, there is nothing to `update` in brick:
```lua
function bricks.update_brick( single_brick )   
end
```

In Arkanoid bricks are arranged in 2d-pattern.
To reproduce it, we need rows and columns.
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

We update and draw each brick by iterating over `bricks.current_level_bricks` and 
calling the corresponding function for each single brick:

```lua
function bricks.draw()
   for _, brick in pairs( bricks.current_level_bricks ) do   --(*1)
      bricks.draw_brick( brick )
   end
end

function bricks.update( dt )
   for _, brick in pairs( bricks.current_level_bricks ) do
      bricks.update_brick( brick )
   end
end
```
(*1): an underscore `_` is a valid Lua name, that is commonly used for dumb variables, 
that are not necessary in the further code. 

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

Constructors for the walls and the bricks have to be placed in `love.load`:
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