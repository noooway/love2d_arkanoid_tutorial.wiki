Everything is mostly in place.

It is time to deal with final screen.
Normally, you would show a player cutscene.

I'll just print something like 'congratulations' and then show a credit list.
Don't be afraid to advertise people who have done some good work. 

```lua
function gamefinished:draw()
   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   love.graphics.printf( "Congratulations!",
			 300, 100, 200, "center" )
   love.graphics.printf( "You have finished the game!",
			 100, 140, 600, "center" )
   love.graphics.printf( "---Credits---",
			 300, 250, 200, "center" )
   love.graphics.printf( "Code",
			 10, 300, 260, "center" )
   love.graphics.setFont( oldfont )

   love.graphics.setFont( bungee_font )
   love.graphics.printf( "Visuals",
			 270, 300, 260, "center" )
   love.graphics.setFont( oldfont )
   love.graphics.printf( "Game tileset by noway [OGA link]",
			 270, 340, 260, "center" )
   love.graphics.printf( "Bungee Inline font by The Bungee Project [google link]",
			 270, 380, 260, "center" )

   love.graphics.setFont( bungee_font )
   love.graphics.printf( "Sound",
			 530, 300, 260, "center" )   
   love.graphics.setFont( oldfont )
end
```

Now, it the code, visuals and sound section I want to mention provide links to the web.
love.print doesn't support any formatted text, so I'll define a button that open the webbrowser on click.

It is ButtonWithURL class.
It is mostly similar to Button, and probably it would be better to use inheretence instead of 
copy-pasting the code. However, I just don't want to overcompicate things.

```lua
function ButtonWithURL:new(o)
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = "button"
   o.text = o.text or "hello"
   o.url = o.url or nil
   o.selected = o.selected or false
   o.position = o.position or vector(300, 300)
   o.tileset_image = o.tileset_image or nil
   o.quad = o.quad or nil
   o.quad_selected = o.quad_selected or nil
   o.width = o.width or 100
   o.height = o.height or 50
   return o
end

function ButtonWithURL:update(dt)
   local mousePos = vector( love.mouse.getPosition() )
   if( self:inside( mousePos ) ) then
	  self.selected = true
   else
	  self.selected = false
   end
end

function ButtonWithURL:draw()
   local text_offset_from_top_border = 5
   if self.selected then
	  love.graphics.rectangle( 'line',
				   self.position.x,
				   self.position.y,
				   self.width,
				   self.height )
	  local r, g, b, a = love.graphics.getColor()
	  love.graphics.setColor( 255, 0, 0, 100 )
	  love.graphics.printf( self.text,
				self.position.x,
				self.position.y + text_offset_from_top_border,
				self.width,
				"center" )
	  love.graphics.setColor( r, g, b, a )
   else
	  love.graphics.rectangle( 'line',
				   self.position.x,
				   self.position.y,
				   self.width,
				   self.height )
	  love.graphics.printf( self.text,
				self.position.x,
				self.position.y + text_offset_from_top_border,
				self.width,
				"center" )	 
   end
end

function ButtonWithURL:mousereleased( x, y, button )
   if self.selected then
	  local sccs = love.system.openURL( self.url )
   end
   return self.selected 
end

function ButtonWithURL:inside( pos )
   return
	  self.position.x < pos.x and
	  pos.x < ( self.position.x + self.width ) and
	  self.position.y < pos.y and
	  pos.y < ( self.position.y + self.height )
end
```


In the gamefinished gamestate, we have to create these buttons with appropriate 
text and URLs and add them into update and draw callbacks.
And also add mousereleased callback.

```lua
function gamefinished:enter()
   gamecode_button = ButtonWithURL:new{
	  text = "Game code by noway",
	  url = "https://github.com/noooway/love2d_arkanoid_tutorial",
	  position = vector( 10, 340 ),
	  width = 260,
	  height = 30      
   }
  .....
end

function gamefinished:update( dt )
   gamecode_button:update( dt )
   love_button:update( dt )
   hump_button:update( dt )
   hc_button:update( dt )
end

   love.graphics.printf( "Code",
			 10, 300, 260, "center" )
   love.graphics.setFont( oldfont )
   gamecode_button:draw()
   love_button:draw()

function gamefinished:mousereleased( x, y, button )
   gamecode_button:mousereleased( x, y, button )
   love_button:mousereleased( x, y, button )
   hump_button:mousereleased( x, y, button )
   hc_button:mousereleased( x, y, button )
end
```



