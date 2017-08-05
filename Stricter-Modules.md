In part [2-01](https://github.com/noooway/love2d_arkanoid_tutorial/wiki/Splitting-Code-Into-Several-Files) I've been talking about splitting the code into several files.

I've adopted a convention that each variable or function declaration should be either local or go 
into module table. The problem of such approach is that it is easy to forget declare a variable local.
In that case, the variable is defined in the global environment. 

There are several approaches to avoid this.
Some of them can be found here: http://lua-users.org/wiki/ModulesTutorial

Let's again take a look at `greetings.lua` module from [2-01](https://github.com/noooway/love2d_arkanoid_tutorial/wiki/Splitting-Code-Into-Several-Files).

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

This only one possible way to handle this problem. Other approaches are available.
Besides, there is [`strict.lua`](http://metalua.luaforge.net/src/lib/strict.lua.html) module serving similar purposes.


```lua
local print = print

_ENV = nil 

local hello_message = "Hello from Greetings module."

local function say_hello()
  print( hello_message )
end

local secret = "IDDQD"

local function reveal_secret() 
  print( secret )
end

local function make_mess()
   mess = "terrible"
end

return {
  say_hello = say_hello,
  reveal_secret = reveal_secret,
  make_mess = make_mess
}
```  