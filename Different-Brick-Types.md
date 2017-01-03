So far all of the bricks react on the ball collision similarly - they disappear on the first hit. 
In this part I'm going to add bricks, that can take several hits. 

To implement different reactions, it is necessary to change the brick response on collision with the ball.
The idea is simple: we know the type of each brick, and we need to check it in collision.
That is, most of the changes will concern the `Brick:react_on_ball_collision` function.

Currently, the brick type is encoded by a two-digit number.
We can continue to work with that, however, it helps code readability to define human readable types. 
It is possible to create a table, that maps two-digit types to human readable. 
Instead, I'll use a simpler approach and just define several methods that determine brick properties based on it's type number. 

<insert fig.>

Brick colors are red, orange, yellow, green, blue and purple.
In the first row bricks are 'simple', in the second -- 'armored', third -- 'scrathed', fourth -- 'cracked'.
Fifth row is 'heavyarmored'.

Appropriate methods are the following: 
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

Now we need a series of funcyions that are going to change types of the brick. 
Armored-to-scratched, 
Scratched-to-cracked. 
We can make them simply by adding 10 to the brick type. 

After brick type is changed we also have to redefine it's quad. 
This is done by calling bricktype-to-quad function. 

```lua
function Brick:armored_to_scrathed()
   self.bricktype = self.bricktype + 10
   self.quad = self:bricktype_to_quad()
end

function Brick:scrathed_to_cracked()
   self.bricktype = self.bricktype + 10
   self.quad = self:bricktype_to_quad()
end
```


Finally, our collision resolution code looks like this: 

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
	 elseif self:is_scrathed() then
		self:scrathed_to_cracked()
	 elseif self:is_cracked() then
		self.to_destroy = true
	 elseif self:is_heavyarmored() then
	 end
   end
end
```


Don't forget to remove heavyarmored bricks from check to next level switch. 

```lua
function BricksContainer:check_if_no_more_bricks()
   local empty_row = true
   for _, brick_row in pairs( self.bricks ) do
	  local brick = next( brick_row )
	  if brick == nil then
	 empty_row = empty_row and true
	  else
	 if brick:is_heavyarmored() then
		empty_row = empty_row and true
	 else
		empty_row = empty_row and false
	 end
	  end
   end
   self.no_more_bricks = empty_row
end
```