Before making full side panel, I want to add graphics to the walls and make them use tiles.

The tiles are pre

Such organisation is common for many UI packs.

We need quad field and tileset description in the Wall class.

```lua
image = love.graphics.newImage( "img/800x600/walls.png" )
local wall_vertical_tile_width = 32
local wall_vertical_tile_height = 96
local wall_vertical_tile_x_pos = 0
local wall_vertical_tile_y_pos = 0
local wall_horizontal_tile_width = 96
local wall_horizontal_tile_height = 26
local wall_horizontal_tile_x_pos = 64
local wall_horizontal_tile_y_pos = 0
local topleft_corner_tile_width = 64
local topleft_corner_tile_height = 64
local topleft_corner_tile_x_pos = 64
local topleft_corner_tile_y_pos = 32
local topright_corner_tile_width = 64
local topright_corner_tile_height = 64
local topright_corner_tile_x_pos = 128
local topright_corner_tile_y_pos = 32
local tileset_width = 192
local tileset_height = 96

function Wall:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "wall"
   o.position = o.position or vector( 0, 0 )
   o.width = o.width or 20
   o.height = o.height or love.window.getHeight()
	  o.vertical_quad = love.graphics.newQuad(
	  wall_vertical_tile_x_pos,
	  wall_vertical_tile_y_pos,
	  wall_vertical_tile_width,
	  wall_vertical_tile_height,
	  tileset_width, tileset_height )
   o.horizontal_quad = love.graphics.newQuad(
	  wall_horizontal_tile_x_pos,
	  wall_horizontal_tile_y_pos,
	  wall_horizontal_tile_width,
	  wall_horizontal_tile_height,
	  tileset_width, tileset_height )
   o.topright_corner_quad = love.graphics.newQuad(
	  topright_corner_tile_x_pos,
	  topright_corner_tile_y_pos,
	  topright_corner_tile_width,
	  topright_corner_tile_height,
	  tileset_width, tileset_height )
   o.topleft_corner_quad = love.graphics.newQuad(
	  topleft_corner_tile_x_pos,
	  topleft_corner_tile_y_pos,
	  topleft_corner_tile_width,
	  topleft_corner_tile_height,
	  tileset_width, tileset_height )
   o.collider = o.collider or {}
   o.collider_shape = o.collider:rectangle( o.position.x,
						o.position.y,
						o.width,
						o.height )
   o.collider_shape.game_object = o
   return o
end
```

Tiles for top and side walls are different.
We could create two different classes like SideWall and TopWall. 
Instead I just put a field layout inside the wall.

Basically, each wall tries to figure out how many tiles fits on it's length.
If wall is top, it draws corner tiles.

```lua
function Wall:draw()
   if ( self.layout == 'top' ) then 
	  love.graphics.draw(
	  	 self.image,
	  	 self.topleft_corner_quad,
	  	 self.position.x,
	  	 self.position.y )
	  love.graphics.draw(
	 self.image,
	 self.topright_corner_quad,			  
	 self.position.x + self.width - topleft_corner_tile_width / 2,
	 self.position.y )
	  local repeat_n_times = 4
	  for i = 0, repeat_n_times do
   	 shift_x = topleft_corner_tile_width +
		i * wall_horizontal_tile_width
   	 love.graphics.draw(
		self.image,
		self.horizontal_quad,
		self.position.x + shift_x,
		self.position.y )
	  end
   elseif self.layout == 'left' then 
	  local repeat_n_times = math.floor(
	 (self.height - topright_corner_tile_height) /
		wall_vertical_tile_height )
	  for i = 0, repeat_n_times do
	 shift_y = topright_corner_tile_height +
		i * wall_vertical_tile_height
	 love.graphics.draw( self.image,
				 self.vertical_quad,
				 self.position.x,
				 self.position.y + shift_y )
	  end
   elseif self.layout == 'right' then
	  local repeat_n_times =
	 math.floor( (self.height - topright_corner_tile_height) /
		   wall_vertical_tile_height )
	  for i = 0, repeat_n_times do
	 if not (self.next_level_portal and i == repeat_n_times - 1) then
		shift_y = topright_corner_tile_height +
		   i * wall_vertical_tile_height
		love.graphics.draw( self.image,
				self.vertical_quad,
				self.position.x,
				self.position.y + shift_y )
	 end
	  end
   else 
	  love.graphics.rectangle( 'line',
						   self.position.x,
				   self.position.y,
				   self.width,
				   self.height )
	  local r, g, b, a = love.graphics.getColor( )
	  love.graphics.setColor( 0, 255, 0, 100 )
	  self.collider_shape:draw( 'fill' )
	  love.graphics.setColor( r, g, b, a )
   end
end
```

One more thing that is left is Next Level bonus.
If the bonus is picked, the portal to the next level opens in the right wall.
Visually, we can represent it simply removing one of the wall tiles.
Switch to the next level is activated by platform-wall collision.

First, start with modification to draw method.

Portal is activated on platform-bonus collision

```lua
	 elseif picked_bonus:is_next_level() then
	    walls_container:react_on_next_level_bonus()
	 end

function WallsContainer:react_on_next_level_bonus()
   for _, wall in pairs(self.walls) do
      wall:react_on_next_level_bonus()
   end   
end

function Wall:react_on_next_level_bonus()
   if self.layout == 'right' then
      self.next_level_portal = true
   end
end
```

If the portal is active, on platform-wall collision we switch to next level.

```lua
	  if another_shape.game_object.name == "wall" then
	 platform:react_on_wall_collision( another_shape, separating_vector )
	 if another_shape.game_object:next_level_portal_active() then
	    game:react_on_next_level_bonus()
	 end
      elseif another_shape.game_object.name == "bonus" then

function game:react_on_next_level_bonus()
   local next_level = level_number + 1 
   if next_level <= #level_sequence.sequence then
	  Gamestate.switch( game, { level_sequence = level_sequence,
				level_number = next_level,
				life_display = life_display,
				score_display = score_display } )
   else
	  Gamestate.switch( gamefinished )
   end	
end
```


This requires separate game:react_on_next_level_bonus method

```lua
function game:react_on_next_level_bonus()
   level_counter = level_counter + 1 
   if level_counter <= #level_sequence.sequence then
	  Gamestate.switch( game, { level_sequence = level_sequence,
				level_counter = level_counter,
				life_display = life_display,
				score_display = score_display } )
   else
	  Gamestate.switch( gamefinished )
   end	
end
```

One more thing: we have to remove walls_container from switch_to_next_level
otherwise the open portal will transfer to the next level.

```lua
function switch_to_next_level()
   if bricks_container.no_more_bricks then
	  level_counter = level_counter + 1
	  if level_counter > #level_sequence.sequence then
	 Gamestate.switch( gamefinished )
	  else
	 Gamestate.switch( game, { level_sequence = level_sequence,
				   level_counter = level_counter,
				   collider = collider,
				   side_panel = side_panel } )
	  end
   end
end
```


