Let's decorate side panel a bit.

First, the background.
Typically, you are going to use some image as a background.
In our case, I want simple two-color variant.
This can be done with love primitives.

The side panel is going to consist of 3 segments: top, middle and bottom.
All 3 of them are just rectangles. Top and bottom colored in the same color.
A constructor for the class looks like that.

```lua
function SidePanel:new( o )   
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   local position_x = 608
   o.width = o.width or 200
   o.height_top = 160
   o.height_middle = 288
   o.height_bottom = 160
   o.position_top = vector( position_x, 0 )   
   o.position_middle = vector( position_x, o.height_top )
   o.position_bottom = vector( position_x, o.height_top + o.height_middle )
   .....       
   return o
end
```

The draw method:

```lua
function SidePanel:draw()
   self:draw_background()
   .....
end


function SidePanel:draw_background()
   local drawtype = 'fill'
   local r, g, b, a = love.graphics.getColor( )
   -- top
   love.graphics.setColor( 255, 102, 0, 255 )
   love.graphics.rectangle("fill",
			   self.position_top.x,
			   self.position_top.y,
			   self.width,
			   self.height_top )
   love.graphics.setColor( 0, 0, 0, 255 )
   love.graphics.rectangle("line",
			   self.position_top.x,
			   self.position_top.y,
			   self.width,
			   self.height_top )
   -- middle
   love.graphics.setColor( 255, 127, 42, 255 )
   love.graphics.rectangle("fill",
			   self.position_middle.x,
			   self.position_middle.y,
			   self.width,
			   self.height_middle )
   love.graphics.setColor( 0, 0, 0, 255 )
   love.graphics.rectangle("line",
			   self.position_middle.x,
			   self.position_middle.y,
			   self.width,
			   self.height_middle )
   -- bottom
   love.graphics.setColor( 255, 102, 0, 255 )
   love.graphics.rectangle("fill",
			   self.position_bottom.x,
			   self.position_bottom.y,
			   self.width,
			   self.height_bottom )
   love.graphics.setColor( 0, 0, 0, 255 )
   love.graphics.rectangle("line",
			   self.position_bottom.x,
			   self.position_bottom.y,
			   self.width,
			   self.height_bottom )   
   love.graphics.setColor( r, g, b, a )      
end
```



There is nothig much to update in it:

```lua
function SidePanel:update( dt )   
end
```

I also want to use Side Panel as a container for the score and life display.

```lua
function SidePanel:new( o )   
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   local position_x = 608
   o.width = o.width or 200
   o.height_top = 160
   o.height_middle = 288
   o.height_bottom = 160
   o.position_top = vector( position_x, 0 )   
   o.position_middle = vector( position_x, o.height_top )
   o.position_bottom = vector( position_x, o.height_top + o.height_middle )
   o.score_display = o.score_display or ScoreDisplay:new( {} )
   o.life_display = o.life_display or LifeDisplay:new( {} )
   return o
end


function SidePanel:update( dt )
   self.score_display:update( dt )
   self.life_display:update( dt )
end


function SidePanel:draw()
   self:draw_background()
   self.score_display:draw()
   self.life_display:draw()
end
```


We also need appropriate changes in game.lua
In constructor, update, draw and gamestate switches we need to replace score and life_dispaly with side_panel.
In collision resolution we have to make sure that these objects are part of the side_panel now.

```lua
side_panel.score_display:react_on_ball_brick_collision( another_shape )
side_panel.life_display:add_life_if_score_reached( side_panel.score_display.score )
```