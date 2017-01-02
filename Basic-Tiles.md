In this part, I want to improve the graphical representation of the game objects.
An idea is to associate each game object with a certain image and use it instead of the circles and rectangles.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/11.png" width="500"/>
</p>

LÖVE has several functions in the [love.graphics](https://love2d.org/wiki/love.graphics) module, which allow to load and display images on the screen. 
In particular, we are interested in [love.graphics.newImage](https://love2d.org/wiki/love.graphics.newImage), which loads an image from the hard drive, [love.graphics.draw](https://love2d.org/wiki/love.graphics.draw), which displays it, and [love.graphics.newQuad](https://love2d.org/wiki/love.graphics.newQuad) which allows to select a rectangular piece from the image and display only this piece, instead of the whole image.

LÖVE operates only with raster formats, such as png or jpg.
This immediately forces us to choose a resolution for the game. 
I use 800x600 (which probably is not optimal these days). 
To fix these parameters, `love.window.setMode` function is called at the start of the game, in the `love.load` in the `main.lua`: 

```lua
function love.load()
   local love_window_width = 800
   local love_window_height = 600
   love.window.setMode( love_window_width,
                        love_window_height,
                        { fullscreen = false } )
   Gamestate.registerEvents()
   Gamestate.switch( menu )
end
```

It is common to draw the graphics in the high resolution first, and then scale down accordingly. 
In my case, I've drawn all the game images in a vector svg format (using [Inkscape](https://inkscape.org/en/) vector graphics editor), which LÖVE doesn't support, and it was necessary to export them into raster.

<insert couple of figs: whole game screen, one object - one file, single file, compromise>

It is common to draw a more-or-less complete game screen to correctly get sizes, proportions, and colors of the different game objects; to obtain a complete impression of how everything looks together.
When this is done, it is necessary to somehow organize the game elements to simplify a further work with them.
There is no right or wrong way of how to do it, as long as your game works. 
However, there are several considerations that you should probably take into account, such as the ease of maintenance of the separate parts of the graphics, and the format, your map editor of choice supports.

At first, it seems logical to create a separate image file for each game object. A certain drawback of such approach is that it is hard to update the graphics, unless you have a support for automation of export.
On the other hand, it allows to fine tune, which images to load, providing some control over memory consumption (for the small games memory is not an issue, but modern AAA-blockbusters are tens of GB in size, mostly due to graphical content, you just can't load it into memory all at once).

Another approach is to put everything into a single file. 
This is fine and used commonly. 
However, when the number of different game objects becomes significant, selecting appropriate quads can become a bit messy. 

I'll use a compromise between the two mentioned approaches and adapt a convention 
that there is a separate file with graphics for each class of objects in the game. 
That is, a separate image file for the bricks, separate for the platform, and so on.

The graphics is stored in the `img/800x600/` folder. 
Now it is necessary to work with it in the code.

The first step is to load and store the images somewhere.
A natural place for this is the corresponding class definition.
We want each instance of the class to have access to the appropriate image and we do not want to copy the image into each object. 
This is an ideal case for a class variable. 

That way, each object of the class can access it and with appropriate quad definition drawn on a screen. 
Class variables are defined in appropriate modules. 

Along with image definition there is some information necessary to define quad.
For the Ball. 

```lua
 image = love.graphics.newImage( "img/800x600/ball.png" )
local x_tile_pos = 0
local y_tile_pos = 0
local ball_tile_width = 18
local ball_tile_height = 18
local tileset_width = 18
local tileset_height = 18
```

Quad itself is defined in the constructor 
For each class object we need to define quad field. 
This is done in constructor. 

```lua
...
   o.quad = o.quad or love.graphics.newQuad( x_tile_pos, y_tile_pos,
		               		 ball_tile_width, ball_tile_height,
				         tileset_width, tileset_height )
...
local x_tile_pos = 0
local y_tile_pos = 0
local ball_tile_width = 18
local ball_tile_height = 18
local tileset_width = 18
local tileset_height = 18
```

While we are here, change the ball radius also:

```lua
   o.radius = o.radius or 9
```

I set default values for quad, but comonly you would need to pass quads as arguments to constructor. 
So I'll also do it in game.enter() 
(Code) 

Finally, we need to change draw methods to display quads instead of rectangles. 
For the ball: 

```lua
function Ball:draw()
   love.graphics.draw( self.image,
   		       self.quad, 
   		       self.position.x - self.radius,
   		       self.position.y - self.radius )
end
```

After test, delete all the other functions. 

Code for the platform is essentially similar, so I won't go over it.

With bricks situation a bit more complicated. 
Bricks can be of different type (Brick type is encoded in the level description). From this type we need to determine quad position in a tileset. 
It is reasonable to define a function for such task: it would accept a brick type and return an appropriate quad. 
We have bricks of diffetent density and color, arranged in a table-like structure in our tileset. 
Basically, lets agree to decode brick types by two-digit number, where first digit is a row In a tileset and the second is a column
( indexing starts from 1 in both cases ).
The function to convert brick type to quad has the following form: 

```lua
function Brick:bricktype_to_quad( bricktype )
   local row = math.floor( id / 10 )
   local col = id % 10
   local x_pos = single_tile_width * ( col - 1 )
   local y_pos = single_tile_height * ( row - 1 )
   return love.graphics.newQuad( x_pos, y_pos,
				 brick_tile_width, brick_tile_height,
				 tileset_width, tileset_height )
end
```

We need to call it when constructing bricks: 

```lua
function Brick:new( o )
   ...
   o.bricktype = o.bricktype or 11
   ...
   o.quad = bricktype_to_quad( o.bricktype )
   return o
end
```

Due to change in brick size, we need to change map dimension to 8x11. 
Also we need some adjustments in blocks placement in BlockContainer:

```lua
function BricksContainer:new( o )
   o = o or {}
   ...
   o.rows = 11
   o.columns = 8
   o.top_left_position = vector( 47, 34 )
   o.horizontal_distance = o.horizontal_distance or 0
   o.vertical_distance = o.vertical_distance or 0
   ...
end
```

I don't want to deal with wall tiles by now, but it is nice to adjust walls position
to get a better representation of the final version of the game screen 

```lua
local defaultThickness = 34
local top_wall_thickness = 26
local right_border_x_pos = 576

function WallsContainer:new( o )
   ...
   o.wall_thickness = o.wall_thickness or defaultThickness
   local left_wall = Wall:new{
	  position = vector( 0, 0 ),
	  width = o.wall_thickness,
	  height = love.window.getHeight(),
	  collider = o.collider
   }
   local right_wall = Wall:new{
	  position = vector( right_border_x_pos, 0 ),
	  width = o.wall_thickness,
	  height = love.window.getHeight(),
	  collider = o.collider
   }
   local top_wall = Wall:new{
	  position = vector( 0, 0 ),
	  width = right_border_x_pos,
	  height = top_wall_thickness,
	  collider = o.collider
   }
   local bottom_wall = Wall:new{
	  position = vector( 0, love.window.getHeight() ),
	  width = love.window.getWidth(),
	  height = o.wall_thickness,
	  collider = o.collider
   }
   ...
end 
```

(*1) This size and position adjustments are back-and-forth boune process.
Do not expect to get everything right on the first pass. 

To demonstrate that everything works as expected, here is a test map with bricks of all type. 
Don't forget to change sequence.lua accordingly. 

```lua
local level = {}

if setfenv then
   setfenv(1, level) -- for 5.1
else
   _ENV = level -- for 5.2
end

name = "everything" 

bricks = {
   {17, 17, 00, 00, 00, 00, 17, 17},
   {17, 00, 00, 00, 00, 00, 00, 17},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {21, 21, 22, 23, 24, 25, 26, 26},
   {31, 31, 32, 33, 34, 35, 36, 36},
   {41, 41, 42, 43, 44, 45, 46, 46},
   {11, 11, 12, 13, 14, 15, 16, 16},
   {00, 00, 00, 00, 00, 00, 00, 00},
   {00, 00, 00, 00, 00, 00, 00, 00},
}


return level
```
