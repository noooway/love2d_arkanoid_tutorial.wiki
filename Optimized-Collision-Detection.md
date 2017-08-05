```lua
function collisions.check_rectangles_overlap( a, b )
   local overlap = false
   local shift_b_x, shift_b_y = 0, 0
   local dist_x = b.position_x - a.position_x
   local dist_y = b.position_y - a.position_y
   if math.abs( dist_x ) <= a.halfwidth + b.halfwidth and
      math.abs( dist_y ) <= a.halfheight + b.halfheight then
	 overlap = true
	 shift_b_x = dist_x / math.abs(dist_x) * (
	    ( a.halfwidth + b.halfwidth ) - math.abs(dist_x) )
	 shift_b_y = dist_y / math.abs(dist_y) * (
	    ( a.halfheight + b.halfheight ) - math.abs(dist_y) )
   end
   return overlap, shift_b_x, shift_b_y
end
```