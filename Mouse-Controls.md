In this part I want to implement mouse controls for the game: the platform follows the mouse cursor, left click launches the ball, and right click - pauses the game.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/3-03.gif" width="500"/>
</p>

In general, to make the platform follow the mouse it is necessary to read the cursor position and then move the platform towards it. The first problem with the mouse controls is that it conflicts with the keyboard: it is going to be confusing if the platform follows the cursor and reacts on arrow keys simultaneously. As a compromise, it is possible to retain the keyboard controls when the cursor is outside of the game window and use the mouse controls when it is inside. LÖVE doesn't provide any built-in ways to make such a check, but it should be possible to implement it using functions from the [`love.window`](https://love2d.org/wiki/love.window) that return window size and position. However, instead of messing with it, I drop the keyboard controls entirely.
```lua
function platform.update( dt )
   platform.follow_mouse( dt )
end
```

The platform can move towards the cursor with a fixed speed (as was the case with the keyboard controls), 
or it can be repositioned under the cursor immediately. I don't like the delay between the cursor and the platform trying to catch up with it, so I use the second variant. It allows cheating: pause the game, position the cursor, continue. I just ignore it.
```lua
function platform.follow_mouse( dt )
   local x, y = love.mouse.getPosition()
   .....
      platform.position.x = x - platform.width / 2
   .....
end
```

The platform will follow the cursor even outside of the area with the bricks, i.e. on a side panel beyond the right wall. It is necessary to correct this situation. When the cursor is outside of the bricks area, the platform should be positioned to touch the walls without overlapping them.
```lua
function platform.follow_mouse( dt )
   local x, y = love.mouse.getPosition()
   local left_wall_plus_half_platform = 34 + platform.width / 2
   local right_wall_minus_half_platform = 576 - platform.width / 2
   if ( x > left_wall_plus_half_platform and
        x < right_wall_minus_half_platform ) then
      platform.position.x = x - platform.width / 2
   elseif x < left_wall_plus_half_platform then
      platform.position.x =
         left_wall_plus_half_platform - platform.width / 2
   elseif x > right_wall_minus_half_platform then
      platform.position.x =
         right_wall_minus_half_platform - platform.width / 2
   end
end
```

To launch the ball on a mouse press, it is necessary to define an appropriate callback.
The function to launch the ball `ball.launch_from_platform` is the same as for the keyboard controls.
```lua
function game.mousereleased( x, y, button, istouch )
   if button == 'l' or button == 1 then
      ball.launch_from_platform()
   elseif 
      .....
   end
end
```

It is also necessary to register the `mousereleased` callback in the "gamestates" module.
```lua
function love.mousereleased( x, y, button, istouch )
   gamestates.state_event( "mousereleased", x, y, button, istouch )
end
```

Finally, the game is paused on the right mouse click.
```lua
function game.mousereleased( x, y, button, istouch )
   if button == 'l' or button == 1 then
      ball.launch_from_platform()
   elseif button == 'r' or button == 2 then
      music:pause()
      gamestates.set_state(
         "gamepaused",
         { ball, platform, bricks, walls, lives_display } )
   end
end
```

In the "gamepaused" state the left click resumes the game, and the right terminates it. 
```lua
function gamepaused.mousereleased( x, y, button, istouch )
   if button == 'l' or button == 1 then
      gamestates.set_state( "game" )
   elseif button == 'r' or button == 2 then
      love.event.quit()
   end   
end
```
In the "menu" and "gamefinished" the reaction on the mouse keys is similar.