Before shipping your game to the public, it is necessary to get rid of the bugs, test, polish and add several game levels.
I have settled on total number of 10.
I won't describe details of this process but it is actually what constitutes significant part of game designer work.

<p align="center">
<img src="https://github.com/noooway/love2d_arkanoid_tutorial/blob/master/doc/img/3-17.png" width="500"/>
</p>

After this is done, we need to distribute the game somehow.
Love provides two possibilities.
First one is to create a .love package (which is just a zip archive) and run it with love interpreter.
Second one is to bind love interpreter together with your game and distibute a self-contained executable file.

Advantage of the first approach is simplicity for the developer.
You don't need to worry about compilation, crosscompilation and so on. Advantage of the second is simplicity for the user. There is no need to install any additional software to run your game.
 
For commercial games you'll most certainly want the second apprach. For this project, however, I'll stick to the first one. 

A helpful tool is [love-release](https://github.com/MisterDA/love-release), which automates distribution.
Besides, it is capable to create stand-alone executables for various platforms.
With external tools such as [love.js](https://github.com/TannerRogalsky/love.js) it is relatively easy to 
create a web-version of your game. Give it a try.

If you are using Linux, creating an *.love archive can be done by Makefile.
I suggest this approach, just for sole joy of typing 'make love' command. 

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

I don't want to go into details of Makefile syntax. 
In short, typing 'make', 'make all' or 'make love' will create a zip archive with all necessary files to run the game.
Typing 'make clean' will delete this archive. 



