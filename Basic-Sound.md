In a typical game, there is a music, playing in the background and sound effects, produced on certain events in the game. In this part, I'm going to add some basic sound effects. 

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/2-13.png" width="500"/>
</p>

Sound effects are either synthesized from scratch, or some prerecorded samples are used.

I don't have any experience with sound synthesis, so the only thing I can recommend are
[sfxr](http://www.drpetter.se/project_sfxr.html)/[bfxr](http://www.bfxr.net/) programs, which are excellent chiptune effects generators (a Lua port of [sfxr exists](https://love2d.org/wiki/sfxr.lua)).

Speaking of sound samples, a couple of cites to look for them are [OpenGameArt](http://opengameart.org/) and [Freesound](https://www.freesound.org/). Another possibility is to look for instrument samples pack, bundled with music-making software (such as [LMMS](https://lmms.io/) or [Hydrogen](http://hydrogen-music.org/hcms/)).
In dealing with samples, [Audacity](http://www.audacityteam.org/) is immensely helpful tool. It allows to extract a part of the track, normalize volume, suppress certain frequencies, and so on. The number of available editing options is more than enough.
Of course, instead of using someone else's samples, you can record your own. Such possibility should not be completely discarded: it is possible to get a decent result (enough to convey the idea) with minimal effort. For example, one of the sounds for this game is a tea cup hit by a pen, recorded on the internal microphone of my computer. Audacity makes the recording process simple enough.
When dealing with samples, my advice to keep track of all file renames.
They would be necessary to compile the proper credits list.

In LÖVE the sounds are stored and played by audio [sources](https://love2d.org/wiki/Source), which are 
a part of the [`love.audio`](https://love2d.org/wiki/love.audio) module. Each source stores a single sound, which is commonly specified on source creation. When needed, the sound can be played with the [`play`](https://love2d.org/wiki/Source:play) method of the source.

*In our game, sound effects are produced only on collisions. I'll describe only ball collision with brick of simple type. The rest is similar.
Typically first you load sound. This is a class variable. ( code )
Then in collision response you play 

First, we need to load the sounds from the HDD. It is good to make them class variables, just like tileset image. I have more than one sound for ball-brick collision and I want to randomly play one of them. *

```lua
local Brick = {}
.....
simple_break_sound = love.audio.newSource(
   "sounds/recordered_glass_norm.ogg",
   "static")   
armored_hit_sound = love.audlocal Brick = {}io.newSource(
   "sounds/qubodupImpactMetal_short_norm.ogg",
   "static")
armored_break_sound = love.audio.newSource(
   "sounds/armored_glass_break_short_norm.ogg",
   "static")
ball_heavyarmored_sound = love.audio.newSource(
   "sounds/cast_iron_clangs_11_short_norm.ogg",
   "static")
```

A good place to play the sound is `react_on_ball_collision` method. 
The sound is chosen according to brick type.
```lua
function Brick:react_on_ball_collision( another_shape, separating_vector )
   local big_enough_overlap = 0.5
   local dx, dy = separating_vector.x, separating_vector.y
   if ( math.abs( dx ) > big_enough_overlap ) or
      ( math.abs( dy ) > big_enough_overlap ) then
         if self:is_simple() then
            self.to_destroy = true
            simple_break_sound:play()
         elseif self:is_armored() then
            self:armored_to_scrathed()
            armored_hit_sound:play()
         elseif self:is_scratched() then
            self:scrathed_to_cracked()
            armored_hit_sound:play()
         elseif self:is_cracked() then
            self.to_destroy = true
            armored_break_sound:play()
         elseif self:is_heavyarmored() then
            ball_heavyarmored_sound:play()
         end
   end
end
```
 
Same for collision of the ball with other brick types and platform-ball, ball-wall, and platform-bonus collisions.

The game is simple, so I've used `love.audio` functions directly instead of any external sound management libraries. But in more complex cases it might be a good idea to use TEsound [link] library, which could simplify sound management.