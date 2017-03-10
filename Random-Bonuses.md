1) Interpret '00' bonus type as random.

```lua
function bonuses.bonustype_denotes_random( bonustype )
   local answer = false
   if bonustype == '00' then
      answer = true
   end
   return answer
end
```


2) When brick is destroyed, check it's bonustype. 
```lua
function bricks.brick_hit_by_ball( i, brick, shift_ball, bonuses )
   if bricks.is_simple( brick ) then
      bonuses.generate_bonus(
         vector( brick.position.x + brick.width / 2,
                 brick.position.y + brick.height / 2 ),
         brick.bonustype )
      table.remove( bricks.current_level_bricks, i )
      simple_break_sound:play()
   .....
   elseif bricks.is_cracked( brick ) then
      bonuses.generate_bonus(
         vector( brick.position.x + brick.width / 2,
                 brick.position.y + brick.height / 2 ),
         brick.bonustype )
      table.remove( bricks.current_level_bricks, i )
      armored_break_sound:play()
   elseif 
   .....
end

function bonuses.generate_bonus( position, bonustype )
   if bonuses.bonustype_denotes_random( bonustype ) then
      bonustype = bonuses.random_bonustype()
   end
   if bonuses.valid_bonustype( bonustype ) then
      bonuses.add_bonus( bonuses.new_bonus( position, bonustype ) )
   end
end

function bonuses.valid_bonustype( bonustype )
   if bonustype and bonustype > 10 and bonustype < 19 then
      return true
   else
      return false
   end
end
```

3) Generate random bonustype
```lua
local bonustype_rng = love.math.newRandomGenerator( os.time() )

function bonuses.random_bonustype()
   -- once in 5 levels (~400 blocks): L or N
   -- once in 10 blocks - any others with roughly equal prob
   local bonustype
   local common_bonuses = { 11, 12, 13, 14, 15, 16 }
   local prob = bonustype_rng:random( 402 )
   if prob == 402 then
      bonustype = 18
   elseif prob == 401 then
      bonustype = 17
   elseif prob > 360 then
      bonustype = common_bonuses[ math.ceil( (prob - 360) / 7 ) ]
   else
      bonustype = nil
   end
   return bonustype
end
```
