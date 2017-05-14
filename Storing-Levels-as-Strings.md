So far I've used tables to store level data.
This is acceptable for small maps, but quickly becomes inconvenient as level size and complexity grows.

A widely used technique is to store levels as text strings. This can be a good solution for medium-sized maps, where tables are too inconvenient and specialized libraries such as Tiled are overkill. 

In this appendix I want to demonstrate this method.

Levels now are stored as strings:
```lua
levels.sequence = {}
levels.sequence[1] = [[  
___________
___________
#_#_###_#_#
#_#_#___#_#
###_##___#_
#_#_#____#_
#_#_###__#_
___________  
]]

levels.sequence[2] = [[
___________
___________
##__#_#_###
#_#_#_#_#__
###__#__##_
#_#__#__#__
###__#__###
___________
]]  --(*1)
```
(\*1): Double square brackets [can be used in Lua](http://lua-users.org/wiki/StringsTutorial) to store multiline strings.

