In this part, new fonts are added into the game.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/3-14.png" width="500"/>
</p>

The current representation for Lives and Score is enough for prototyping but wouldn't hurt to improve it a bit.

Fonts, embedded in Love, are good for prototyping, but may not fit nicely with other art. This can fixed to some extent by using custom fonts.

Except for the single embedded font, Love [supports two ways](https://love2d.org/wiki/Tutorial:Fonts_and_Text) to specify custom fonts: by font *.ttx file, or by image. 

A good place to start looking for fonts is [Google fonts](https://fonts.google.com/) Be sure to check license agreement for the font of your choice. In case of Arcanoid, I thought that [Bungee Inline](https://fonts.google.com/specimen/Bungee+Inline) is a good fit.

After downloading, I've placed them in the fonts folder.

Now, in ScoreDisplay we need to load the font. Similarly to tileset, it is convinient to make a font a class variable.

```lua
local bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 30 )
```

In the draw method, we need to save the old font, set the new one, print something with it, and restore the old font. I also want to remove the rectangle around the text.


1) Score display:
```lua
local score_display = {}
local position = vector( 650, 32 )
local width = 120
local height = 65
local separation = 35

local bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 30 )

function score_display.draw()
   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   local r, g, b, a = love.graphics.getColor( )
   love.graphics.setColor( 255, 255, 255, 230 )
   love.graphics.printf( "Score:",
                         position.x,
                         position.y,
                         width,
                         "center" )
   love.graphics.printf( score_display.score,
                         position.x,
                         position.y + separation,
                         width,
                         "center" )
   love.graphics.setFont( oldfont )
   love.graphics.setColor( r, g, b, a )
end
```

2) Lives display
```lua
local position = vector( 620, 500 )
local width = 170
local height = 65
local separation = 35
local bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 30 )

function lives_display.update( dt )
end

function lives_display.draw()
   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   local r, g, b, a = love.graphics.getColor( )
   love.graphics.setColor( 255, 255, 255, 230 )
   love.graphics.printf( "Lives: " .. tostring( lives_display.lives ),
                         position.x,
                         position.y,
                         width,
                         "center" )
   love.graphics.setFont( oldfont )
   love.graphics.setColor( r, g, b, a )
end
```

3) Gamepaused
```lua
bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 40 )

function gamepaused.draw()
   for _, obj in pairs( game_objects ) do
      if type(obj) == "table" and obj.draw then
         obj.draw()
      end
   end
   gamepaused.cast_shadow()

   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   love.graphics.printf( "Game Paused...",
                         108, 110, 400, "center" )
   love.graphics.setFont( oldfont )
end

function gamepaused.cast_shadow()
   local r, g, b, a = love.graphics.getColor( )
   love.graphics.setColor( 10, 10, 10, 100 )
   love.graphics.rectangle("fill",
                           0,
                           0,
                           love.graphics.getWidth(),
                           love.graphics.getHeight() )
   love.graphics.setColor( r, g, b, a )
end
```

4) Gamefinished
```lua
bungee_font = love.graphics.newFont(
   "/fonts/Bungee_Inline/BungeeInline-Regular.ttf", 30 )

function gamefinished.draw()
   local oldfont = love.graphics.getFont()
   love.graphics.setFont( bungee_font )
   love.graphics.printf( "Congratulations!",
                         235, 200, 350, "center" )
   love.graphics.printf( "You have finished the game!",
                         100, 240, 600, "center" )
   love.graphics.setFont( oldfont )
end
```
```