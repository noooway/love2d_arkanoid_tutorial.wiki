Next thing is to do side panel on the right.

Apart from it we also need to make wall tiles.
In this section I'll start from basic positioning and after that add some fancy fonts and tiles to walls.

Lets start from score display.
Basically, this a rectangle with some text, so this class is mostly similar to the button.
The difference is that it doesn't need to track coursor position and that it has to store the score.
I also remove quad fields.

```lua
local vector = require "vector"
local love = love
local setmetatable = setmetatable

local ScoreDisplay = {}

if setfenv then
   setfenv(1, ScoreDisplay) -- for 5.1
else
   _ENV = ScoreDisplay -- for 5.2
end

function ScoreDisplay:new( o )
   o = o or {}
   setmetatable(o, self)
   self.__index = self
   o.name = o.name or "score_display"
   o.position = o.position or vector( 670, 32 )
   o.width = o.width or 100
   o.height = o.height or 65
   o.score = o.score or 0
   o.separation = o.separation or 25
   return o
end

function ScoreDisplay:update( dt )
end

function ScoreDisplay:draw()
   love.graphics.rectangle( 'line',
				self.position.x,
				self.position.y,
				self.width,
				self.height )
   love.graphics.printf( "Score:",
			 self.position.x,
			 self.position.y,
			 self.width,
			 "center" )
   love.graphics.printf( self.score,
			 self.position.x,
			 self.position.y + self.separation,
			 self.width,
			 "center" )
end

return ScoreDisplay
```


Apart from that, we need to display this score.
I use  love.graphics.printf function, which allows to position text in ceter of the specified rectangle.

Also it is necessary to add construction,nupdate and draw.
We also have to pass it to level change and pause functions.

```lua
local BonusesContainer = require "BonusesContainer"
local ScoreDisplay = require "ScoreDisplay"
local HC = require "HC"
.....
   score_display = args.score_display or
	  ScoreDisplay:new( {} )
.....
   walls_container:update( dt )
   score_display:update( dt )
   resolve_collisions( dt )
.....
   walls_container:draw()
   score_display:draw()

	 Gamestate.switch( game, { level_sequence = level_sequence,
				   level_counter = level_counter,
				   collider = collider,
				   walls_container = walls_container,
				   score_display = score_display } )
.....
	  Gamestate.switch( gamepaused,
			{ level_sequence = level_sequence,
			  level_counter = level_counter,
			  level = level,
			  collider = collider,
			  balls_container = balls_container,
			  platform = platform,
			  walls_container = walls_container,
			  bricks_container = bricks_container,			  
			  bonuses_container = bonuses_container,
			  score_display = score_display } )
.....
   bonuses_container = nil
   score_display = nil
```



We need to update score on each brick destruction.
This is done in resolve_collisions.

```lua
	 elseif another_shape.game_object.name == "brick" then
	    ball:react_on_brick_collision( another_shape, separating_vector )
	    another_shape.game_object:react_on_ball_collision(
	       ball.collider_shape,
	       (-1) * vector( separating_vector.x, separating_vector.y )  )
	    score_display:react_on_ball_brick_collision( another_shape )
	 end
```

We have to pass the brick to analyse it's type.

```lua
function ScoreDisplay:react_on_ball_brick_collision( brick_shape )
   local brick = brick_shape.game_object
   if brick.to_destroy then
	  if brick:is_simple() then
	 self.score = self.score + 10
	  elseif brick:is_cracked() then
	 self.score = self.score + 30
	  end
   end
end
```


One more thing to add is life display. 
It is mostly similar to score display, except for life instead of score, so I won't comment much on it.
Also there is no need to upate it on collisions.
It probably would be a good idea to use inheritance, but I'll just copy-paste the code. 

Let's also make it react on life bonus.

```lua
		  .....
  elseif picked_bonus:is_life() then
    life_display:add_new_life()
  end


function LifeDisplay:add_new_life()
   self.life = self.life + 1
end

function LifeDisplay:lose_life()
   self.life = self.life - 1
end
```

Let's also add new life after certain score point is reached. Say, each 3000.

```lua
   o.lives_added_from_score = o.lives_added_from_score or 0

function LifeDisplay:add_life_if_score_reached( score )
   print( score )
   local score_milestone = (self.lives_added_from_score + 1) * 3000
   if score >= score_milestone then
      self:add_new_life()
      self.lives_added_from_score = self.lives_added_from_score + 1
   end
end
```

We could put the score check into update, but in practice since we increase score only on 
brick destruction, we can put the check immediately after score_display:react_on_ball_brick_collision:

```lua
	score_display:react_on_ball_brick_collision( another_shape )
 life_display:add_life_if_score_reached( score_display.score )
```