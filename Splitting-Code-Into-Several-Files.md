In this part I'm finally going to split the `main.lua` into several smaller files.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/ch_2_rewrite/doc/img/2-01.png" width="500"/>
</p>

In Lua, a main program can load external files using `require` function.
When a file is `require`d, the code inside it is executed.
By default, the execution takes place in the global environment of the main program.
Thus, every variable that is not declared `local`, will be visible in the main program. 
The `local` variables are accessible only from to the file, and do not pollute the global environment.
If the external file has a `return` statement, it's value would be the result of the `require` statement
in the main program.

External files are typically arranged to return a table with all the necessary definitions.
Auxiliary functions and variable are declared `local` and are not added to the resulting table. 

For demonstration, suppose there is a `greetings.lua` file with the following content:
```lua
local greetings = {}  --(*1)

greetings.hello_message = "Hello from Greetings module."

function greetings.say_hello()
  print( greetings.hello_message )
end

local secret = "IDDQD"

function greetings.reveal_secret() 
  print( secret )
end

function make_mess()
   mess = "terrible"
end

return greetings --(*2)
```


In interpreter
```lua
> greet = require "greetings"
> greet.hello_message
Hello from Greetings module.
> greet.say_hello()
Hello from Greetings module.
> greet.secret
nil
> greet.reveal_secret()
IDDQD
> mess
nil
> greet.mess
nil
> greet.make_mess()
stdin:1: attempt to call a nil value (field 'make_mess')
stack traceback:
        stdin:1: in main chunk
        [C]: in ?
> make_mess()
> mess
terrible
```


With such a simple approach it is necessary to be careful not to accidentally put a declaration 
in the global scope. Every declaration should be either `local` or go into `greetings` table.
I plan to address this issue in the Appendix. 

Following this scheme, in the current code it is necessary to move each 
table in a separate file and add a return statement returning this table. 
```lua
local levels = {}
levels.current_level = 1
levels.gamefinished = false
levels.sequence = {}
.....
return levels
```

After that, in the `main.lua` it is necessary to `require` these files:
```lua
local ball = require "ball"
local platform = require "platform"
local bricks = require "bricks"
local walls = require "walls"
local collisions = require "collisions"
local levels = require "levels"

.....
```
Apart from that, the code rest of the code in the `main.lua` doesn't change. 

The only thing I want to introduce in this chapter is `vector` module from [HUMP](https://github.com/vrld/hump).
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

