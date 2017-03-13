The current representation for Lives and Score is enough for prototyping but wouldn't hurt to improve it a bit.

Fonts, embedded in Love, are good for prototyping, but may not fit nicely with other art. 
This can fixed to some extent by using custom fonts. 

Except for the single embedded font, Love supports two ways to specify custom fonts: by font *.ttx file, or by image. 
https://love2d.org/wiki/Tutorial:Fonts_and_Text

A good place to start looking for fonts is google fonts https://fonts.google.com/
Be sure to check license agreement for the font of your choice. 
In case of Arcanoid, I thought that Bungee Inline  https://fonts.google.com/specimen/Bungee+Inline is a good fit.

After downloading, I've placed them in the fonts folder.

Now, in ScoreDisplay we need to load the font. 
Similarly to tileset, it is convinient to make a font a class variable.

```lua
local bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 30 )
```


In the draw method, we need to save the old font, set the new one, 
print something with it, and restore the old font.
I also want to remove the rectangle around the text.

```lua
function ScoreDisplay:draw()
   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   local r, g, b, a = love.graphics.getColor( )
   love.graphics.setColor( 255, 255, 255, 230 )
   love.graphics.printf( "Score:",
			 self.position.x,
			 self.position.y,
			 self.width,
			 "center" )
   love.graphics.printf( self.score,
			 self.position.x,
			 self.position.y + self.separation,
			 self.width,
			 "center" )
   love.graphics.setFont( oldfont )
   love.graphics.setColor( r, g, b, a )
end
```

The new font require some adjustments in the width and height of the display:

```lua
function ScoreDisplay:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "score_display"
   o.position = o.position or vector( 670, 32 )
   o.width = o.width or 70
   o.height = o.height or 65
   o.score = o.score or 0
   o.separation = o.separation or 35
   return o
end
```

The height property is not used any longer.


Changes in Life Display are mostly similar.
