Right now the program is quite small. 
However, very soon I'm going to add a couple of features so that amount of code will grow sufficiently.
It is much better to separate program into different files to ease it's maintanance. 

I'm going to make a separate file for the ball, the brick and the platform table that were defined previously.

#### Digression on Lua modules
Typically, a module in Lua is a file, that contains a definition for a table with some functions and variables.
In such case, this table is a result of 'require'ing module file.
It is stored in some variable in the program.
  some_module = require "some_module_file"

Here is an example module. Suppose it is saved in `greetings.lua` file

```lua
local print = print --(*1)

local greetings = {}  --(*2)

if setfenv then  --(*3)
   setfenv(1, greetings) -- for 5.1
else
   _ENV = greetings -- for 5.2
end

--(*4)  

hello_message = "Hello from Greetings module."  --(*5)
greetings.hi_message = "Hi from Greetings module." 

function say_hello() --(*6)
  print( hello_message )
end

function greetings.say_hi() 
  print( hi_message )
end

return greetings --(*6)
```

The location (*1) can be used to load other modules. We'll need it later.
(*2) declares a temporary name, used for a table which is module going to return.

If-else structure at (*3) changes scope of a file from global to module table. 
This idiom is slightly different for Lua 5.1 and Lua 5.2
By default, a scope in the module is global. 
That is, any nonlocal variable will be visible to a whole program.

The place (*4) is for actual useful properties. 
At (*5) two module variables are declared: 
We can prefix a variable with a module table name: both forms are equivalent in the result they produce.
hi_message is prefixed with module temporaty name. This form with module prefix produces same 
result to form without prefix used in hello_message. Result is equivalent.
At (*6) two functions are declared inside the module. Again, one declaration is prefixed with
module table name and result is equivalent to form without prefix. 
At (*6) a table with module variables and funtions is returned. This is going to be 
a result of require "greetings" expression.

We then require it from the main program: 

```lua
greet = require "greetings"
greet.say_hello()
greet.say_hi()
```

#### Modules for The Ball, The Brick, and The Platform
Let's start from module for the ball.
According to what have been said, there is some boilerplate code, necessary to define module.

```lua
local love = love

local ball = {}

if setfenv then
   setfenv(1, ball) -- for 5.1
else
   _ENV = ball -- for 5.2
end

...

return ball
```

The first step is to move ball properties from previous example to position <*2> in ball.lua.

```lua
...
if setfenv then
   setfenv(1, ball) -- for 5.1
else
   _ENV = ball -- for 5.2
end

position_x = 300
position_y = 300
speed_x = 300
speed_y = 300
radius = 10
 ...
```

Another thing that is useful to do is to notice that our previous `love.update()` and `love.draw()` functions
can be split in noninteracting parts, regarding update and draw of the ball, the brick and platform independently.

Therefore, it is convenient to define update and draw function in each module. 
In the case of the ball:

```lua
...
radius = 10

function update( dt )
   position_x = position_x + speed_x * dt
   position_y = position_y + speed_y * dt
end

function draw()
   local segments_in_circle = 16
   love.graphics.circle( 'line',
			 position_x,
			 position_y,
			 radius,
			 segments_in_circle )
end
...
```
   
Those pieces are added after properties definitions. 
One thing to point out, is that we have to place `local love = require love` line in the beginning of the `ball.lua`
Without this line we won't be able to call `love.graphics.circle` in the body of `draw()`

In the `main.lua` we need to replace parts regarding ball update and draw by calls to update and draw from 

```lua
ball module. 
function love.update( dt )
   ball.update( dt )
   ...
end
 
function love.draw()
   ball.draw()
   ...
end
```

Changes in brick.lua and platform.lua are quite similar, so I won't stop on them.
After this is done, it is necessary to load created modules from the main.lua
This is done by placing the following lines in the beginning of the file.

```lua
local platform = require "platform"
local ball = require "ball"
local brick = require "brick"
```