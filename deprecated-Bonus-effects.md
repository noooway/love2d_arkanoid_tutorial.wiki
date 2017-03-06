In this chapter I'll consider only accelerate/decelerate ball, increase/decrease platform. 

After bonus is spawned, we need to resolve its collision with the platform.

This is done in resolve collision function. 

At first, it might be tempting to put bonus effects in the Platform class, since we catch all bonuses with the platform.
That is, to define platform:react_on_bonus_collision method and perform case analysis of the bonus type there. 

However typically involves other bodies, which we won't have access to from the platform object. 
For example, acceleration bonus results in increase of the ball speed. 
Therefore, to get access to them, it is better to put switch on bonus type in resolve_collision in the game.lua.

```lua
function resolve_collisions( dt )
   -- Platform
   local collisions = collider:collisions( platform.collider_shape )
   for another_shape, separating_vector in pairs( collisions ) do
	  if another_shape.game_object.name == "wall" then
	 platform:react_on_wall_collision( another_shape, separating_vector )
	  elseif another_shape.game_object.name == "bonus" then
	 local picked_bonus = another_shape.game_object
	 if picked_bonus:is_slowdown() then
		....
	 elseif picked_bonus:is_accelerate() then
		....
	 elseif picked_bonus:is_increase() then
		....
	 elseif picked_bonus:is_decrease() then
		....
	 end
	 another_shape.game_object:react_on_platform_collision(
		platform.collider_shape,
		(-1) * vector( separating_vector.x, separating_vector.y ) )
	  end 
   end
   ....
end
```

Don't forget to include bonus response on the collision with the platform (typically it should just disappear).

Method, that determine type of the bonus, are basically similar to determination of the brick type:

```lua
function Bonus:is_slowdown()
   local col = self.bonustype % 10
   return ( col == 1 )
end

function Bonus:is_accelerate()
   local col = self.bonustype % 10
   return ( col == 5 )
end

function Bonus:is_increase()
   local col = self.bonustype % 10
   return ( col == 3 )
end

function Bonus:is_decrease()
   local col = self.bonustype % 10
   return ( col == 6 )
end
```


Lets start from accelerating/decelerating ball speed, since it seems the most simple. 
For accelerate-decelerate, the only object involved is the ball.

```lua
	   .....
 if picked_bonus:is_slowdown() then
	ball:react_on_slow_down_bonus()
 elseif picked_bonus:is_accelerate() then
	ball:react_on_accelerate_bonus()
 elseif picked_bonus:is_increase() then

	   .....
```

So we need a couple of functions inside the Ball class to handle its reaction: increase_speed and decrease_speed. 

```lua
function Ball:react_on_slow_down_bonus()
   local slowdown = 0.7
   self.speed = self.speed * slowdown
end

function Ball:react_on_accelerate_bonus()
   local accelerate = 1.3
   self.speed = self.speed * accelerate
end
```

Actual amount of decrease/increase speed is not important right now, we can tweak it later. 

Now lets deal with increase-decrease of platform size bonuses. 
```lua
	 elseif picked_bonus:is_increase() then
    platform:react_on_increase_bonus()
  elseif picked_bonus:is_decrease() then
    platform:react_on_decrease_bonus()
  end
```

It reqiures to change width of the platform. 
This leads to necessety of changing collider_shape. 
Apart from that, change of quad is also necessary. 
Also we have to take care to make different sizes of the platform react differently on the bonuses.
For this we need size field in the constructor:

```lua
       o.speed = o.speed or vector( 300, 0 )
   o.size = o.size or "norm"
   o.width = o.width or platform_norm_tile_width
   o.height = o.height or platform_norm_tile_height
```

After that, platform reaction on bonus is:
I'll illustrate just decrease; increase is analogous. 

```lua
function Platform:react_on_decrease_bonus()
   if self.size == "norm" then
	  self.width = platform_small_tile_width
	  self.height = platform_small_tile_height
	  self.quad = love.graphics.newQuad( platform_small_tile_x_pos,
					 platform_small_tile_y_pos,
					 platform_small_tile_width,
					 platform_small_tile_height,
					 tileset_width, tileset_height )
	  self.size = "small"
   elseif self.size == "large" then
	  self.width = platform_norm_tile_width
	  self.height = platform_norm_tile_height
	  self.quad = love.graphics.newQuad( platform_norm_tile_x_pos,
					 platform_norm_tile_y_pos,
					 platform_norm_tile_width,
					 platform_norm_tile_height,
					 tileset_width, tileset_height )
	  self.size = "norm"	 
   end
   self.collider:remove( self.collider_shape )
   self.collider_shape = nil
   self.collider_shape = self.collider:rectangle(
	  self.position.x,
	  self.position.y,
	  self.width,
	  self.height )
   self.collider_shape.game_object = self
end
```

Finally, we need to remove bonus object on collision.
This is done similarly to brick destruction.
That is, we need to raise an appropriate flag in the bonus object 
and check it in BonusContainer:update

```lua
function Bonus:react_on_platform_collision( another_shape, separating_vector )
   self.to_destroy = true
end

function BonusesContainer:update( dt )
   for i, bonus in pairs( self.bonuses ) do
	  bonus:update( dt )
	  if bonus.to_destroy then
	 bonus.collider:remove( bonus.collider_shape )
	 self.bonuses[i] = nil
	  end
   end   
end
```
