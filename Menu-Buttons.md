Now it is time to make buttons in the main menu and pause screen.
This requires definition of the Button class

I want to make two buttons: play and quit in each of these screens. 

Button is a rectangle with an image or a text. 
In that sense, this class is similar to the Wall.

We can start from simple implementation, which is just a rectangle with sometext.
We don't need collider in the Button.
Apart from class template we need rectangle position and size, and also some text.

```lua
function Button:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "button"
   o.position = o.position or vector( 300, 300 )
   o.width = o.width or 100
   o.height = o.height or 50
   o.text = o.text or "hello"
   ...
   return o
end
```


Another thing we need is a method to tell, wheather the button was clicked.
At first it seems that it should be possible to define a callback function, which is going to do some actions on click. 
For example, switch gamestate.
However, such arrangement won,t work correctly.
Remember, gamestate has to be changed from the gamestate module.

I don't want to make keyboard controls and concentrate only on mouse. 

Therefore in the Button class we need a flag to signal, wheather or not the button was clicked.
It is going to be raised when the mouse however over the button and it's value going to be returned in mouseclick callback.

```lua
function Button:new( o )
   ....
   o.text = o.text or "hello"
   o.selected = o.selected or false
   return o
end
```

We need a method to tell,  wheather or not a point is inside the button.

```lua
function Button:inside( pos )
   return
	  self.position.x < pos.x and
	  pos.x < ( self.position.x + self.width ) and
	  self.position.y < pos.y and
	  pos.y < ( self.position.y + self.height )
end
```

Then we need to check if mouse hovers over the button.
If mouse coursor is inside the button region, we raise the flag.

```lua
function Button:update( dt )
   local mousePos = vector( love.mouse.getPosition() )
   if( self:inside( mousePos ) ) then
	  self.selected = true
   else
	  self.selected = false
   end
end
```


To check, wheather the button was clicked, we need to check a mouse click event. 
If it happened when the button was selected, we get an button click event.

```lua
function Button:mousereleased( x, y, button )
   return self.selected 
end
```

Using the selected flag, we can also change appearane of the Button when the coursor howers over it.

```lua
function Button:draw()
   if self.selected then
		 .....
	 love.graphics.rectangle( 'line',
				  self.position.x,
				  self.position.y,
				  self.width,
				  self.height )
	 local r, g, b, a = love.graphics.getColor()
	 love.graphics.setColor( 255, 0, 0, 100 )
	 love.graphics.print( self.text,
				  self.position.x,
				  self.position.y )
	 love.graphics.setColor( r, g, b, a )
		 .....
   else
		 .....
	 love.graphics.rectangle( 'line',
				  self.position.x,
				  self.position.y,
				  self.width,
				  self.height )
	 love.graphics.print( self.text,
				  self.position.x,
				  self.position.y )	 
		 .....
   end
end
```


### Quads
Simple buttons are enough to prototype.
However for a finished game we typically need more advanced visual representation.
This is done by quads.
We need two quads, one for selected and one for nonselected state of the button.

```lua
image = love.graphics.newImage( "img/800x600/buttons.png" )
button_tile_width = 128
button_tile_height = 64
play_button_tile_x_pos = 0
play_button_tile_y_pos = 0
quit_button_tile_x_pos = 0
quit_button_tile_y_pos = 64
selected_x_shift = 128
tileset_width = 256
tileset_height = 128

function Button:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "button"
   o.position = o.position or vector( 300, 300 )
   o.width = o.width or 100
   o.height = o.height or 50
   o.text = o.text or "hello"
   o.selected = o.selected or false
   o.quad = o.quad or nil
   o.quad_selected = o.quad_selected or nil
   return o
end
```

We also need to update the draw method.

```lua
function Button:draw()
   if self.selected then
	  if self.quad_selected then
	 love.graphics.draw( self.image,
				 self.quad_selected, 
				 self.position.x, self.position.y )
	  else
	 love.graphics.rectangle( 'line',
				  self.position.x,
				  self.position.y,
				  self.width,
				  self.height )
	 local r, g, b, a = love.graphics.getColor()
	 love.graphics.setColor( 255, 0, 0, 100 )
	 love.graphics.print( self.text,
				  self.position.x,
				  self.position.y )
	 love.graphics.setColor( r, g, b, a )
	  end
   else
	  if self.quad then
	 love.graphics.draw( self.image,
				 self.quad, 
				 self.position.x, self.position.y )
	  else
	 love.graphics.rectangle( 'line',
				  self.position.x,
				  self.position.y,
				  self.width,
				  self.height )
	 love.graphics.print( self.text,
				  self.position.x,
				  self.position.y )	 
	  end
   end
end
```

Finally, we need to create those buttons in the menu and pause gamestates, update and draw them accordingly.

```lua
function menu:enter()
   start_button = Button:new{
	  text = "New game",
	  position = vector( (800 - Button.button_tile_width) / 2, 200),
	  selected = true,
	  width = Button.button_tile_width,
	  height = Button.button_tile_height,
	  quad = love.graphics.newQuad(
	 Button.play_button_tile_x_pos,
	 Button.play_button_tile_y_pos,
	 Button.button_tile_width,
	 Button.button_tile_height,
	 Button.tileset_width,
	 Button.tileset_height ),
	  quad_selected = love.graphics.newQuad(
	 Button.play_button_tile_x_pos + Button.selected_x_shift,
	 Button.play_button_tile_y_pos,
	 Button.button_tile_width,
	 Button.button_tile_height,
	 Button.tileset_width,
	 Button.tileset_height )
   }
   quit_button = Button:new {
	  text = "Quit",
	  position = vector( (800 - Button.button_tile_width) / 2, 310),
	  width = Button.button_tile_width,
	  height = Button.button_tile_height,
	  quad = love.graphics.newQuad(
	 Button.quit_button_tile_x_pos,
	 Button.quit_button_tile_y_pos,
	 Button.button_tile_width,
	 Button.button_tile_height,
	 Button.tileset_width,
	 Button.tileset_height ),
	  quad_selected = love.graphics.newQuad(
	 Button.quit_button_tile_x_pos + Button.selected_x_shift,
	 Button.quit_button_tile_y_pos,
	 Button.button_tile_width,
	 Button.button_tile_height,
	 Button.tileset_width,
	 Button.tileset_height )
   }   
end

function menu:update(dt)
   start_button:update()
   quit_button:update()
end

function menu:draw()
   start_button:draw()
   quit_button:draw()
end

function menu:mousereleased( x, y, button )
   if start_button:mousereleased( x, y, button ) then
	  Gamestate.switch( game, { level_counter = 1 } )
   elseif quit_button:mousereleased( x, y, button ) then
	  love.event.quit()
   end   
end


function menu:leave()
   start_button = nil
   quit_button = nil
end
```


Changes in the gamepaused state are mostly similar.

