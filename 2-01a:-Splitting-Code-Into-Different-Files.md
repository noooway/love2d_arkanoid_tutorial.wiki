In this part I'm finally going to split the `main.lua` into several smaller files.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/ch_2_rewrite/doc/img/2-01_v3.png" width="500"/>
</p>

Module in Lua are typically return tables. 
The simplest way is to move previously defined table into corresponding files.
```lua
local levels = {}
levels.current_level = 1
levels.gamefinished = false
levels.sequence = {}
.....
return levels
```

Basically, the code doesn't change. 
The only thing I want to introduce in this chapter is `vectors` module from HUMP [link].
It allows to simplify some arithmetics 
```lua
local vector = require "vector"

local ball = {}
ball.position = vector( 200, 500 )
ball.speed = vector( 700, 700 )
ball.radius = 10

function ball.update( dt )
   ball.position = ball.position + ball.speed * dt
end

function ball.draw()
   local segments_in_circle = 16
   love.graphics.circle( 'line',
			 ball.position.x,
			 ball.position.y,
			 ball.radius,
			 segments_in_circle )   
end
```

In the `main.lua` it is necessary to `require` the other files:
```lua
local ball = require "ball"
local platform = require "platform"
local bricks = require "bricks"
local walls = require "walls"
local collisions = require "collisions"
local levels = require "levels"

.....
```
The rest of the code in the `main.lua` doesn't change. 