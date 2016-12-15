Ok, we can detect collisions. 
Now it's time to deal with how our objects react on them, i.e. with the collision resolution.

In our current setting we have 4 types of collisions: ball-brick, ball-wall, ball-platform, and platform-wall.
Certainly, they should be resolved differently.
Right now, in the `resolve_collisions` function we can query `collider` for collisions with the `collider_shape` of any game object. `HC` would return all other colliding shapes, but we have no way to tell, which game objects they belong to. To proceed, we need to identify not only colliding shapes, but also corresponding game objects.

Hopefully, the trick is simple.
For each game object, we need to add another field into it's `collider_shape` table, referencing this game object itself.
Here is an example for the `Ball` class:

```lua
function Ball:new( o )
   .....
   o.name = o.name or "ball"
   .....
   o.collider_shape = o.collider:circle( o.position.x,
					 o.position.y,
					 o.radius )
   o.collider_shape.game_object = o --(*1)
   return o
end
```
(\*1): `o` is the new ball object we are constructing. `o.collider_shape` is the `HC`-shape object, used by
`HC` to detect collisions. Internally, `o.collider_shape` is just a Lua table, so we can manually add the new field `game_object` to this table (as long as it doesn't mess with how `HC` works).  

Same line, `o.collider_shape.game_object = o` should be added to the `Brick`, `Wall` and `Platform` classes.

This way, in the `resolve_collision` function we can get access to all properties of the 
second colliding object by referencing `another_shape.game_object` table.

```lua
function resolve_collisions( dt )
   for another_shape, delta in pairs( collider:collisions( ball.collider_shape ) ) do
	  local toprint = string.format(
                            "Ball is colliding with %s. Separating vector = (%s,%s)", 
                            another_shape.game_object.name, delta.x, delta.y)
	  print( toprint )     
   end
end
```

Note that another crucial ingredient for this trick to work is the field `name` in each of the `Ball`, `Wall`, `Platform` and `Brick` classes. It allows to identify the type of the other object, that participates in the collision.

Now that we now what objects are colliding we can call appropriate methods that describe object's reaction
on collision:
```lua
function resolve_collisions( dt )
   -- Platform
   local collisions = collider:collisions( platform.collider_shape )
   for another_shape, separating_vector in pairs( collisions ) do
      if another_shape.game_object.name == "wall" then
         platform:react_on_wall_collision( another_shape, separating_vector )
      end
   end
   -- Ball
   local collisions = collider:collisions( ball.collider_shape )
   for another_shape, separating_vector in pairs( collisions ) do
      if another_shape.game_object.name == "wall" then
         ball:react_on_wall_collision( another_shape, separating_vector )
      elseif another_shape.game_object.name == "platform" then
         ball:react_on_platform_collision( another_shape, separating_vector )
      elseif another_shape.game_object.name == "brick" then
         ball:react_on_brick_collision( another_shape, separating_vector )   --(*1a)
         another_shape.game_object:react_on_ball_collision(                  --(*1b)
            ball.collider_shape,
            (-1) * vector( separating_vector.x, separating_vector.y )  )     --(*1c)
      end
   end
end
```
(\*1): In ball-brick collision we call both callback for the ball to react on the brick (\*1a), 
and for the brick to react on the ball (\*1b). Note that we have to reverse `separating_vector` for `react_on_ball_collision` (\*1c), since it is expected to point outside of the shape that 
experiences collision with another one.

Ok, so we have 4 types of collisions: ball-brick, ball-wall, ball-platform, and platform-wall.
For now, the only reaction will to be to deny platform pass the walls, change ball speed on collision with anything, and destroy brick on collision with the ball.

For platform-wall we simply need to shift platform position by separating vector. 
It is also necessary to synchronize the new position with HC shape.

```lua
function Platform:react_on_wall_collision( other, separating_vector )
   self.position = self.position + separating_vector
   self.collisions.shape:moveTo( self.position.x + self.width / 2,
   				 self.position.y + self.height / 2 )   
end
```

Platform is not affected by the ball, so we do not need `Platform:react_on_ball_collision` for now.

For ball, for we have 3 similar functions ( we'll make them different later ):

```lua
function Ball:react_on_wall_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
end

function Ball:react_on_brick_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
end

function Ball:react_on_platform_collision( another_shape, separating_vector )
   self.position = self.position + separating_vector
   self.collider_shape:moveTo( self.position:unpack() )
   self:normal_rebound( separating_vector )
end
```

`Ball:normal_rebound` function works like this:

```lua
function Ball:normal_rebound( separating_vector )
   local big_enough_overlap = 1
   local vx, vy = self.speed:unpack()
   local dx, dy = separating_vector.x, separating_vector.y
   local new_vx, new_vy
   if math.abs( dx ) > big_enough_overlap then
	  new_vx = -vx
   else
	  new_vx = vx
   end
   if math.abs( dy ) > big_enough_overlap then
	  new_vy = -vy
   else
	  new_vy = vy
   end
   self.speed = vector( new_vx, new_vy )
end
```

If overlap over x or y-axis is big enough (i.e. more than 0.5 pixel), we reverse direction of the relevant speed 
component.

It is also necessary to shift the ball initial position so it doesn't start colliding with bricks.
This can be done by providing postion with constructor call or just by changing defualt position value.

```lua
function Ball:new( o )
   .....
   o.position = o.position or vector( 500, 500 )
   .....
end
```

One last thing we can do for now is to make brick disappear on collision with the ball.
For brick to annihilate, we have to manually erase it from bricks_container table.
Also, we should call a proper destructor, but there is no need for it right now.
The mechanism is following: we add a flag to_destroy into the Brick class, which we raise on collision with the ball.

```lua
function Brick:new( o )
   ...
   o.collider_shape.game_object = o
   o.to_destroy = o.to_destroy or false
   return o
end


function Brick:react_on_ball_collision(	another_shape, separating_vector )
   local big_enough_overlap = 0.5
   local dx, dy = separating_vector.x, separating_vector.y
   if ( math.abs( dx ) > big_enough_overlap ) or
	  ( math.abs( dy ) > big_enough_overlap ) then
	 self.to_destroy = true
   end
end
```

Then, we check these flags for each brick in bricks_container update() function.
We remove bricks with to_destroy == true flag from the bricks_container.bricks table.
For now, there is no need for nontrivial destructor for brick, except for we manually remove brick's shape from the collider to facilitate garbage collection.

```lua
function BricksContainer:update( dt )
   for i, brick_row in pairs( self.bricks ) do
	  for j, brick in pairs( brick_row ) do
	 brick:update( dt )
	 if brick.to_destroy then
			brick.collider:remove( brick.collider_shape )
		self.bricks[i][j] = nil
	 end
	  end
   end   
end
```