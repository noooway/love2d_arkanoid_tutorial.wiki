So far, one important part has been missing - the game over condition.

The mechanics is simple.
We need to remove one life if all the ball escape through the bottom part of the screen. 
Then we need to make changes in our life-keeping variable. 
If the amount of lives becomes less than zero, we show the game over screen.

The first thing is a place to store lives.
I define a separate class for such purpose.
The remaining lives are stored in the `lives` field, on start there are 5 lives.
`update` callback is empty.
The `draw` method displays remaining lives in the bottom-right corner of the screen.
```lua
function LivesDisplay:new( o )
   .....
   o.name = o.name or "lives_display"
   o.position = o.position or vector( 680, 500 )
   o.lives = o.lives or 5
   return o
end

function LivesDisplay:update( dt )
end

function LivesDisplay:draw()
   love.graphics.print( "Lives: " .. tostring( self.lives ),
                        self.position.x,
                        self.position.y )
end
```

The new LiveDisplay instance is created in the `game:enter`.
Don't forget to require the new class. 
```lua
function game:enter( previous_state, ... )
   args = ...
   .....
   level_filename = "levels/" .. level_sequence.sequence[ level_counter ]
   level = args.level or require( level_filename )
   lives_display = args.lives_display or LivesDisplay:new()
   collider = args.collider or HC.new()
   .....
end
```

We also need to display the lives counter:
```lua
function game:draw()
   ball:draw()
   platform:draw()
   bricks_container:draw()
   walls_container:draw()
   lives_display:draw()
end
```

Next thing is decreasing lives condition.
We can implement it using existing setup with bottom wall and monitor ball collision with this wall. 
Alternatively we can just monitor ball y coordinate. 
If it becomes greater than screen height, we remove the ball. 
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
   local top_wall = Wall:new{
      position = vector( 0, 0 ),
      width = right_border_x_pos,
      height = top_wall_thickness,
      collider = o.collider
   }
   o.walls.left = left_wall
   o.walls.right = right_wall
   o.walls.top = top_wall
   return o
end
```

If the ball left the screen, we decrease the lives counter.
If the amount of remaining lives drops below zero, we switch to gameover screen.

```lua
function game:update( dt )
   platform:update( dt )
   ball:update( dt )
   check_no_more_balls()
   .....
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