Traditionally, level is started with ball glued to platform and launched on key press. 
In this part, I'm going to deal with such a behavior. 

At first sight, to glue the ball, we just need to set its velocity tozero and then make it react on key presses similarly to the platform. However, with such approach, when the ball is glued and the platform is pressed against the wall, the ball will slide over the platform. I want traditional mechanics, where ball doesn't move. In order to do this, we can fix a distance between the centers of the ball and the platform. When platform moves, we update ball position relatively to the platform. So, in the Ball class we need a stuck_to_platform flag and a separation_from_platform_center distance. Level is started with ball stuck to platform. So we need an initial displacement, which is set as default for platform-ball distance. Default value for flag is true.

```lua
local ball_x_shift = -28
local platform_height = 16
local platform_starting_pos = vector( 300, 500 )
ball.stuck_to_platform = true
ball.separation_from_platform_center = vector(
   ball_x_shift, -1 * platform_height / 2 - ball.radius - 1 )
ball.position = platform_starting_pos +
   ball.separation_from_platform_center
```