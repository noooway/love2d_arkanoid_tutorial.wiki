So far I've used tables to store level data.
This is acceptable for small maps, but quickly becomes inconvenient as level size and complexity grows.

A widely used technique is to store levels as text strings. This can be a good solution for medium-sized maps, where tables are too inconvenient and specialized libraries such as Tiled are overkill. 

In this appendix I want to demonstrate this method.

Levels now are stored as strings. 
Lets agree that space ' ' and underscore '_' denote absence of brick.
That way it is possible to use underscores to visually indicate borders of the map.
```lua
levels.sequence = {}
levels.sequence[1] = [[
___________

# # ### # #
# # #   # #
### ##   # 
# # #    # 
# # ###  # 
___________
]]

levels.sequence[2] = [[
___________

##  # # ###
# # # # #  
###  #  ## 
# #  #  #  
###  #  ###
___________
]]  --(*1)
```
(\*1): Double square brackets [can be used in Lua](http://lua-users.org/wiki/StringsTutorial) to define multiline strings.

It is necessary to parse theses strings.
In this case, simple regexp matching is sufficient.

```lua
function bricks.construct_level( level_bricks_arrangement )
   bricks.no_more_bricks = false
   local row_index = 0
   for row in level_bricks_arrangement:gmatch( '(.-)\n' ) do
      row_index = row_index + 1
      print( "row", row_index, row )
      local col_index = 0
      for bricktype in row:gmatch('(.)') do
         col_index = col_index + 1
         print( "col", col_index, bricktype )
         if bricktype == '#' then
            local new_brick_position_x = bricks.top_left_position_x +
               ( col_index - 1 ) *
               ( bricks.brick_width + bricks.horizontal_distance )
            local new_brick_position_y = bricks.top_left_position_y +
               ( row_index - 1 ) *
               ( bricks.brick_height + bricks.vertical_distance )
            local new_brick = bricks.new_brick( new_brick_position_x,
                                                new_brick_position_y )
            table.insert( bricks.current_level_bricks, new_brick )
         end
      end
   end
end
```