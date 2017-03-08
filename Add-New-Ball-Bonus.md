1) Storage for the balls and constructor for a single one. 
```lua
balls.current_balls = {}
balls.no_more_balls = false

function balls.new_ball( position, speed, stuck_to_platform )
   return( { position = position,
             speed = speed,
             radius = balls.radius,
             collision_counter = 0,
             stuck_to_platform = stuck_to_platform,
             quad = balls.quad } )
end
```

2) Update and draw
```lua
function balls.update_ball( single_ball, dt, platform )
   single_ball.position = single_ball.position + single_ball.speed * dt
   if single_ball.stuck_to_platform then
      balls.follow_platform( single_ball, platform )
   end   
end

function balls.update( dt, platform )
   for _, ball in pairs( balls.current_balls ) do
      balls.update_ball( ball, dt, platform )
   end
   balls.check_escape_from_screen()
end

function balls.draw_ball( single_ball )
   love.graphics.draw( balls.image,
                       single_ball.quad, 
                       single_ball.position.x - single_ball.radius,
                       single_ball.position.y - single_ball.radius )
end

function balls.draw()
   for _, ball in pairs( balls.current_balls ) do
      balls.draw_ball( ball )
   end
end
```



