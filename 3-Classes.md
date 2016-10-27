According to a well known programming rule of thumb, if, in a human language statement of a
problem, there is a certain concept that has it's own name, or can be clearly pointed out and described, 
it is a good idea to create a corresponding entity to model it in a program — a function, a data structure, or a class, or a method, or whatever.

In our case, three concepts that have been already identified are the ball, the brick, and the platform.
A good next step is to define separate classes for each of them, describing their behaviour. 

####A digression on Lua class system.
In Lua, a class is just a table, containing class functions (methods) and class variables. 
Each instance of the class is also a table, configured such that any missing field is looked at the class-table. 
This is done by configuring `__index` metamethod, which is called when an inquired field is missing in the table ( see details at ).

Here is an example:

```lua
  class_A = { name = "The Class",
              say_hello_method = function( object )
                  print( "hello from " .. object.name ) 
              end }
  class_A.name
  == > "The Class"              --(*1)
  class_A.say_hello_method( class_A )
  == > hello from The class   --(*2)

  object_of_class_A = {}
  object_of_class_A.name
  == > *Error*       --(*3)
  object_of_class_A.__index = class_A
  setmetatable( object_of_class_A, object_of_class_A )
  object_of_class_A.name 
  = = > "The Class" --(*4)
  object_of_class_A.say_hello_method( object_of_class_A )
  = = > hello from The Class
  object_of_class_A.name = "An object"
  object_of_class_A.say_hello_method( object_of_class_A )
  = = > hello from An Object --(*5)
```

(\*1): Field `name` in the `class_A` table is set to "The Class"  
(\*2): We call a function, stored in the field `say_hello_method` of the `class_A` table.  
It expects a single argument "object". We pass `class_A` itself as such argument. 
(\*3): We define a table `object_of_class_A`. Before `setmetatable` call, attempt to index `name` field returns error.  
(\*4): After metatable for `object_of_class_A` is set, it is possible to index `name` value.  
However, at this point field `name` is not set at `object_of_class_A`, so attempt to index it results in redirection to metatable. 
In this case, metatable is `class_A` and value of it's `name` field is 'The Class'.    
(\*5): We set field `name` in the `object_of_class_A`. 
Now it can be successfully indexed without redirection to metatable.  
The field `say_hello_method` does not present in `object_of_class_A` and it's value is searched for in the metatable ( `class_A` ).


There is a syntactic trick in Lua, which simplifies writing and calling methods — the colon syntax.
When a method is called and it's name is prefixed by the colon, a table before ':' is substituted as a first formal parameter of the method:

```lua
   some_table:function_inside_table() → some_table.function_inside_table( some_table )
```

That way it is possible to write:

```lua
  class_A:say_hello_method()
  == > hello from The Class
  object_of_class_A:say_hello_method()
  = = > hello from An Object 
```

It is also possible to define methods using colon syntax. 
In that case, a first formal parameter with name 'self' is implied.

```lua
function some_table:function_inside_table( arg1, arg2, etc )  → function some_table.function_inside_table( self, arg1, arg2, etc )
  ...                                                                                                   ...
end	                                                                                             end
```

In our case: 

```lua
function class_A:self_say_hello_method( hello_ending )
  print( "self-hello from " .. self.name .. hello_ending )
end
class_A:self_say_hello_method( "!!!" )	
= = > self-hello from The Class!!!
object_of_class_A:self_say_hello_method( "???" )
= = > self-hello from An Object???
```

The dot and the colon forms can be mixed freely: 

```lua
object_of_class_A.self_say_hello_method( object_of_class_A, "!!!" )
= = > self-hello from An Object!!!
```

A common Lua idiom to define class looks like this:

```lua
function Class:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "Class"
   o.property_1 = o.property_1 or 10
   o.property_2 = o.property_2 or 20
   ...
   return o
end
```

After a call to the Class:new() method it will return a table with __index pointing to Class table,
and some properties with predefined values. Effectively, it's an object of the class Class. 

One more thing: in Lua syntax 
   some_function{} 
is identical to 
   some_function( {} )
It is commonly found in calls to class constructors, so don't be surprised. 

####Defining the game object classes.
A common convention is to start class names from capital letter.
Let's convert the ball module to the Ball class using class constructor definition idiom:

```lua
		 1 local vector = require "vector"  --(*1)
  2 local love = love
  3 local setmetatable = setmetatable
  4 
     ...
 12 
 13 function Ball:new( o )
 14    o = o or {}
 15    setmetatable(o, self)
 16    self.__index = self
 17    o.name = o.name or "ball"
 18    o.radius = o.radius or 10  -- (*2)
 19    o.position = o.position or vector( 300, 300 ) --(*3)
 20    o.speed = o.speed or vector( 300, 300 )
 21    return o
 22 end
```

(*1) I'm using HUMP vector module [link], which contains a class definition for a 2d-vector. It is used at (*3)
(*2) All the necessary ball properties are placed in the constructor
(*3) Position and speed are now vector objects.

Update and draw function now become methods, defined with a colon syntax.

```lua
function Ball:update( dt )
   self.position = self.position + self.speed * dt
end

function Ball:draw()
   local segments_in_circle = 16
   love.graphics.circle( 'line',
			 self.position.x,
			 self.position.y,
			 self.radius,
			 segments_in_circle )
end
```

No other changes are needed for the Ball.
Procedure to define Brick and Platform classes is mostly similar.
By and large, there is no need for a separate Platform class, since we are not going to have more than one platform. 
However, it is convinient to have this class just for standartisation and unification. 

After classes definition, in love.load() we need to call constructors of the classes to create game objects, which
we are going to update and draw.

```lua
function love.load()
   ball = Ball:new{}
   platform = Platform:new{}
   brick = Brick:new{}
end
```

In love.update and love.draw, the only change is basically replacement of '.' by ':' .

```lua
function love.update( dt )
   ball:update( dt )
   platform:update( dt )
   brick:update( dt )
end
 
function love.draw()
   ball:draw()
   platform:draw()
   brick:draw()
end
```

While syntactically simple, it marks a shift of point of view from tables and functions inside them to classes and methods.

**Possible todo: Use hump.classes instead?**