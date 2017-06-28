Before shipping your game to the public, it is necessary to add several game levels, get rid of the bugs, test, and polish everything. I won't describe details of this process but it is actually what constitutes significant part of game development work.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/3-17.png" width="500"/>
</p>

After your game reaches release quality, it is necessary to distribute it somehow.
LÖVE provides two possibilities to package a game into a distributable form.
The first method is to create a `.love` file (which is in fact just a zip archive), that can be
executed by the LÖVE interpreter. The second method is to bind the LÖVE interpreter together with the 
game and to distribute a self-contained executable file.

Advantage of the first approach is simplicity for the developer: `.love` file creation can be done easily.
Advantage of the second is simplicity for the user: there is no need to install any additional software to run your game.

For this project, I'll use a simple method. 
For commercial games the second approach is preferable.  
I plan to address it in one of the appendices.
A helpful tool is [love-release](https://github.com/MisterDA/love-release), which automates distribution.
Besides, it is capable to create stand-alone executables for various platforms.
With external tools such as [love.js](https://github.com/TannerRogalsky/love.js) it is relatively easy to 
create a web-version of your game. Give it a try.

If you are using GNU/Linux, a `*.love` archive creation can be done by `make` utility.
I suggest this approach, just for sole joy of typing `make love` command. 

```make
NAME=love2d_arkanoid_tutorial

all: love

love:
		zip -r ${NAME}.love *.lua \
				fonts img levels sounds \
				credits.txt Makefile \
				../LICENSE ../README.md

clean:
		rm -f *.love
```

There are [lots of](https://gist.github.com/isaacs/62a2d1825d04437c6f08) [tutorials](https://www.cs.swarthmore.edu/~newhall/unixhelp/howto_makefiles.html) [describing](http://mrbook.org/blog/tutorials/make/) Makefile syntax.
In short, 
```make
# comment
# (note: the <tab> in the command line is necessary for make to work) 
target: dependency1 dependency2 .....
      <tab> command

dependency1: .....
      <tab> .....
```
Typing `make target` will look for targets with names `dependency1`, `dependency2` 
and execute commands for them. 

In short, typing `make`, `make all` or `make love` will create a zip archive with all 
the necessary files to run the game. Typing `make clean` will delete this archive. 