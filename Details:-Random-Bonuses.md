One minor feature I want to add now, is generation of random bonuses on brick destruction.
Currently, all bonuses are hardcoded in the level description.

I want some chance of spawning random bonus on brick destruction.
We can devise a special symbol, say, '??' in the level description to denote random bonus on destruction,  different from '00' meaning no bonus. 

However, I won't do such distinction and just use '00' as a random bonus type.

Creation of new bonus on brick destruction happens in BonusesContainer:add_bonus
We need to insert there a check on bonustype in new_bonus_properties, passed from BricksContainer
If it equals to '00', then we need to generate random bonus type.

```lua
function BonusesContainer:add_bonus( new_bonus_properties )
   local bonustype = new_bonus_properties.bonustype
   if bonustype == '00' then
	  bonustype = Bonus:random_bonustype()
   end
   new_bonus_properties.bonustype = bonustype
   local new_bonus = Bonus:new( new_bonus_properties )
   table.insert( self.bonuses, new_bonus )
end
```

As of actual bonustype generation, there are a lot of way to do it.
I use the following scheme: once in 5 levels, life or next level drops.
Once in 10 blocks drops any other bonus with roughly equal probability.

In the rest 400 cases, we need bonus spawn in 40 of them.
That is prob > 360. 

SInce we are using math.random, it is also necessary to initilize random number generator to
prevent identical random sequence each time.
This is done by creating new rng with love.math.newRandomGenerator

```lua
bonustype_rng = love.math.newRandomGenerator( os.time() )

function Bonus:random_bonustype()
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
	  bonustype = common_bonuses[ math.ceil( (prob - 360)/7 ) ]
   else
	  bonustype = nil
   end
   return bonustype
end
```


TODO:

```lua
1) function switch_to_next_level()
   if bricks_container.no_more_bricks then
	  level_counter = level_counter + 1
	  if level_counter > #level_sequence.sequence then
	 Gamestate.switch( gamefinished )
	  else
	 Gamestate.switch( game, { level_sequence = level_sequence,
				   level_counter = level_counter,
				   collider = collider,
				   side_panel = side_panel } )
	  end
   end
end
```

убрать collider = collider.
Довольно много менять придется.
Еще, видимо, придется, как-то его очищать и удалять в game:leave

2) 

```lua
function BonusesContainer:add_bonus( new_bonus_properties )
   local new_bonus = Bonus:new( new_bonus_properties )
   table.insert( self.bonuses, new_bonus )
end
```

Вставить проверку на нулевой bonustype и не создавать новый бонус в этом случае.
Тоже придется много менять.

3) Убрать print из bonus new

4) Вставить тестовые переходы между уровнями, ускорение-замедление, сброс положения.