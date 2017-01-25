So far all of the bricks react on the ball collision similarly - they disappear on the first hit. 
In this part I'm going to add bricks, that can take several hits. 

To implement different reactions, it is necessary to change the brick response on collision with the ball.
The idea is simple: we know the type of each brick, and we need to check it in collision.
That is, most of the changes will concern the `Brick:react_on_ball_collision` function.

Currently, the brick type is encoded by a two-digit number.
We can continue to work with that, however, it helps the code readability to define human readable types. 
It is possible to create a table, that maps two-digit types to human readable descriptions. 
Instead, I'll use a simpler approach and just define several methods that determine brick properties based on it's type number. 

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/c5d74506af9d4e5b1f8023470f7c98b9cff9fdbe/2-12_DifferentBrickTypes/img/800x600/bricks.png" width="300"/>
</p>

Brick colors are blue, green, orange, orange, purple, red and yellow.
In the first row bricks are 'simple', in the second -- 'armored', third -- 'scratched', fourth -- 'cracked'.
Fifth row is 'heavyarmored'.

The appropriate methods are following: 
```lua
function Brick:is_simple()
   local row = math.floor( self.bricktype / 10 )
   return ( row == 1 )
end

function Brick:is_armored()
   local row = math.floor( self.bricktype / 10 )
   return ( row == 2 )
end

function Brick:is_scratched()
   local row = math.floor( self.bricktype / 10 )
   return ( row == 3 )
end

function Brick:is_cracked()
   local row = math.floor( self.bricktype / 10 )
   return ( row == 4 )
end

function Brick:is_heavyarmored()
   local row = math.floor( self.bricktype / 10 )
   return ( row == 5 )
end
```

If the brick is 'simple', it is destroyed on the collision with the ball.
If it is 'armored', after collision it's type is changed to 'scratched'. 
'Scratched' becomes 'cracked'. 'Cracked' is destroyed on collision. 
'Heavyarmored' bricks are unaffected by collisions.

Here is a template for case analysis in the `Brick:react_on_ball_collision`:
```lua
function Brick:react_on_ball_collision( another_shape, separating_vector )
   local big_enough_overlap = 0.5
   local dx, dy = separating_vector.x, separating_vector.y
   if ( math.abs( dx ) > big_enough_overlap ) or
      ( math.abs( dy ) > big_enough_overlap ) then
         if self:is_simple() then
            .....
         elseif self:is_armored() then
            .....
         elseif self:is_scratched() then
            .....
         elseif self:is_cracked() then
            .....
         elseif self:is_heavyarmored() then
            .....
         end
   end
end
```

If the brick should be destroyed, it is enough to simply raise the `to_destroy` flag. 
To change brick type, it is convenient to have a special functions: `armored_to_scratched` and `scratched_to_cracked`. We can implement them simply by adding 10 to the brick type. 
After brick type is changed we also have to redefine it's quad; this is done by calling the 
`bricktype_to_quad` method.

```lua
function Brick:armored_to_scratched()
   self.bricktype = self.bricktype + 10
   self.quad = self:bricktype_to_quad()
end

function Brick:scratched_to_cracked()
   self.bricktype = self.bricktype + 10
   self.quad = self:bricktype_to_quad()
end
```

With these functions, the collision resolution code looks like this: 
```lua
function Brick:react_on_ball_collision(	another_shape, separating_vector )
   local big_enough_overlap = 0.5
   local dx, dy = separating_vector.x, separating_vector.y
   if ( math.abs( dx ) > big_enough_overlap ) or
	  ( math.abs( dy ) > big_enough_overlap ) then
	 if self:is_simple() then
		self.to_destroy = true
	 elseif self:is_armored() then
		self:armored_to_scratched()
	 elseif self:is_scratched() then
		self:scratched_to_cracked()
	 elseif self:is_cracked() then
		self.to_destroy = true
	 elseif self:is_heavyarmored() then
	 end
   end
end
```

It is also necessary not to forget to remove 'heavyarmored' bricks from check for next level switch:
```lua
function BricksContainer:check_if_no_more_bricks()
   local empty_row = true
   for _, brick_row in pairs( self.bricks ) do
      local __, brick = next( brick_row )
      if brick == nil then                  --(*1)
         empty_row = empty_row and true
      else
         if brick:is_heavyarmored() then    --(*2)
            empty_row = empty_row and true
         else
            empty_row = empty_row and false 
         end
      end
   end
   self.no_more_bricks = empty_row
end
```
(\*1): If there are no more bricks in the row, the row is empty.   
(\*2): If there are bricks, but their type is 'heavyarmored', we ignore them.      