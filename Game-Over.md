So far, one important component has been missing - the game over condition.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/ch_2_rewrite/doc/img/2-07.png" width="500"/>
</p>

The mechanics is simple: it is necessary to add a lives counter 
and remove one life if the ball escapes through the bottom border of the screen. 
If the amount of lives becomes less than zero, the game over screen is shown.

I define a separate table `lives_display`, similar to the `ball` and the `platform`. 
The lives are stored in the `lives` field; on start there are 5 of them.
```lua
local lives_display = {}
lives_display.lives = 5
```

The `update` function is empty, the `draw` displays 
the remaining lives in the bottom-right corner of the screen
defined by `lives_display.position = vector( 680, 500 )`.
```lua
function lives_display.update( dt )
end

function lives_display.draw()
   love.graphics.print( "Lives: " .. tostring( lives_display.lives ),
			lives_display.position.x,
			lives_display.position.y )
end
```

The `lives_display` has to be required from the `main.lua`:
```lua
.....
local walls = require "walls"
local lives_display = require "lives_display"
local collisions = require "collisions"
.....
```

After that it is necessary to make changes in the `love.draw()` callback to 
display the lives counter:
```lua
function love.draw()
   .....
   elseif gamestate == "game" then
      .....
      walls.draw()
      lives_display.draw()                 --(*1)
   elseif gamestate == "gamepaused" then
      .....
      lives_display.draw()                 --(*1)
      love.graphics.print(
         "Game is paused. Press Enter to continue or Esc to quit",
         50, 50)
   elseif 
   .....
end
```
(\*1): lives counter is displayed in the "game" and "gamepaused" states.  
I make similar changes to `love.update` even though the `lives_display.update` does nothing.

Now to the lives decreasing.
It is possible to implement it by monitoring the ball collision with the existing bottom wall. 
Alternatively we can just monitor ball y-coordinate: if it becomes greater than screen height, we remove the ball. 
I'll use the second method and remove the bottom wall.

```lua
function Ball:update( dt, platform )
   self.position = self.position + self.speed * dt
   self.collider_shape:moveTo( self.position:unpack() )
   self:check_escape_from_screen()
end

function Ball:check_escape_from_screen()
   local x, y = self.position:unpack()
   local ball_top = y - self.radius
   if ball_top > love.graphics.getHeight() then
      self.to_destroy = true
   end
end

function WallsContainer:new( o )
   .....
   o.walls.left = left_wall
   o.walls.right = right_wall
   o.walls.top = top_wall
   return o
end
```

If the ball leaves the screen, we decrease the lives counter.
If the amount of remaining lives drops below zero, we switch to gameover screen.
```lua
function game:update( dt )
   ball:update( dt )
   .....
   check_no_more_balls()
   switch_to_next_level()
end

function check_no_more_balls()
   if ball.to_destroy then
      ball:destroy()
      lives_display:lose_life()
      if lives < 0 then
         platform:destroy()
         bricks_container:destroy()
         walls_container:destroy()
         Gamestate.switch( gameover,
                           { level_sequence = level_sequence,
                             level_counter = level_counter,
                             level = level,
                             collider = collider,
                             lives_display = lives_display,
                             ball = ball,
                             platform = platform,
                             walls_container = walls_container,
                             bricks_container = bricks_container } )
      else
         ball = Ball:new( { collider = collider } )      
      end
   end
end

function LivesDisplay:lose_life()
   self.lives = self.lives - 1
end
```

The GameOver gamestate is similar to the "Game Paused" state, except the 'Game Over!' message
and reaction on 'Enter' key: the game is restarted from the first level and there is no need 
to pass back the `game_objects` table.
```lua
function gameover:enter( previous_state, ... )
   game_objects = ...
end

function gameover:update( dt )
end

function gameover:draw()
   for _,obj in pairs( game_objects ) do
      if type(obj) == "table" and obj.draw then
         obj:draw()
      end
   end
   self:cast_shadow()
   love.graphics.print(
      "Game over. Press Enter to continue or Esc to quit",
      50, 50)
end

function gameover:keyreleased( key, code )
   if key == 'return' then      
      Gamestate.switch( game, { level_counter = 1 } )
   elseif  key == 'escape' then
      love.event.quit()
   end    
end
```