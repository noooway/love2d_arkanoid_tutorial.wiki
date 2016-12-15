Before shipping your game to the public, it is necessary to get rid of the bugs, test, polish and add several game levels.
I have settled on total number of 10.
I won't describe details of this process but it is actually what constitutes significant part of game designer work.

After this is done, we need to distribute the game somehow.
Love provides two possibilities.
First one is to create a .love package (which is just a zip archive) and run it with love interpreter.
Second one is to bind love interpreter together with your game and distibute a self-contained executable file.

Advantage of the first approach is simplicity for the developer.
You don't need to worry about compilation, crosscompilation and so on. Advantage of the second is simplicity for the user. There is no need to install any additional software to run your game.
 
For commercial games you'll most certainly want the second apprach. For this project, however, I'll stick to the first one.

If you are using Linux, creating an *.love archive can be done by Makefile.
I suggest this approach, just for sole joy of typing 'make love' command. 

```make
NAME=love2d_arkanoid_tutorial

all: love

love:
		zip -r ${NAME}.love *.lua \
				fonts HC img levels sounds \
				credits.txt Makefile \
				../LICENSE ../README.md

clean:
		rm -f *.love
```

I don't want to go into details of Makefile syntax. 
In short, typing 'make', 'make all' or 'make love' will create a zip archive with all necessary files to run the game.
Typing 'make clean' will delete this archive. 

A helpful tool is [love-release](https://github.com/MisterDA/love-release), which automates distribution.

With external tools such as [love.js](https://github.com/TannerRogalsky/love.js) it is relatively easy to 
create a web-version of your game. Give it a try.

### Announcing your game:
To some extend, this work should be done by your publisher.
However, for a hobby project some things have to be done manually.
Publisher are doing this kind of work professionally.
However, some basic things can be done manually.
Below is a bunch of cites and forums, where you can announce your newly-created game.
Look for amount of Views/Comments/Likes to see, which of them have most active community.

Making a product is only quarter of the work.
You also have to distribute it and provide support. 

It is twofold.
First, it can provide a feedback for your game, which would allow you to improve it.
Second, it allows to increase Love community. More interesting projects and more buzz in forums
will attract greater number of people to Love. Which means bigger community.
Which, in turn, results in better support, more libraries, more interesting projects. 

A general advice:
Post a couple of screenshots and a gameplay video.
If possible, provide link to source code. 
If you post an announcement on a forum, the topic will become obsolete very soon, unless you bump
it regularly -- be prepared to write (or prepare in advance) a sequence of updates to post roughly once a week.


####Love2d-devoted resources:
That's where most active audience can be found:

1) [Love forums](https://love2d.org/forums/)  
This place you already should know and love.
This is absolutely must. 
Even if your game is in a prototype state.
Also do try to get your game to Love projects wiki section. 
Here is an example of early announcement [link].

2) [Reddit Love2d](https://www.reddit.com/r/love2d/)  
[Example](https://www.reddit.com/r/love2d/comments/5gkc56/tutorial_on_making_arkanoidtype_game_with_love2d/)

3) Github:   
[A curated list of amazingly awesome LÖVE libraries, resources and shiny things.](https://github.com/love2d-community/awesome-love2d).

4) Facebook:  
[list of LOVE groups]

Also, don't forget local LÖVE-devoted resources:

5) Vk ( popular russian social network )  
[Разработка игр в LÖVE (LOVE2D, LOVE)](https://vk.com/club61441078)

####Forums of other Lua-based game engines:
Show these lost souls the power of LÖVE.  
Most frequently, the following surface up: [Corona](https://forums.coronalabs.com/),
[Gideros](http://giderosmobile.com/forum/), [MOAI](http://getmoai.com/forums/),
[Defold](https://forum.defold.com/c/Show-your-Defold-work), [Amulet](https://groups.google.com/forum/#!forum/amulet-forum).
Here is a more [comprehensive list](http://stackoverflow.com/questions/5053134/what-is-a-good-game-engine-that-uses-lua).


####General social networks:
Make sure to post announces of your game at least on your personal pages.
Also, it is nice to get your game to some game-devoted publics, such as: [list-of-groups]

  Facebook, twitter, instagramm.
In Facebook, announce it on your personal page and also create a personal
page for the project.

####Video blogs:
Make sure to create a short video for youtube. 
Also consider popular streaming platforms: twitch. 

####If your game is opensource:
The world of opensource gaming is a barren desert ( with a couple of rare oases ). Any drop of liquid counts.
The most active community used to be found at OGA and FreeGameDev. 

1) [OpenGameArt](http://opengameart.org/)

2) [FreeGameDev](http://forum.freegamedev.net/)

####Game Development Forums (international and local):  
Usually they have project showcase for indie or beginner's.

1) [Reddit gamedev](https://www.reddit.com/r/gamedev/)

2) [Gamejolt](http://gamejolt.com/forums)  
There is also a devlog format, which looks promising (haven't tested). http://gamejolt.com/devlogs

3) [Itch](https://itch.io/community)  
This is also a marketplace. 

4) [Fig](https://www.fig.co/)  
Newly announced crowdfunding platform, specially for gamedev.
This can be useful, if you are planning to raise money for development.
Currently, this is for professionals mostly, but worth keeping an eye on.
Probably they'll start a section with prototypes soon.

Local (in russian):  
1) [GameDev.ru](http://www.gamedev.ru/forum/)

2) [gcup](https://gcup.ru/forum/)

3) [make-games](http://make-games.ru/forum/)
Not very active, but you won't lose much posting an announcement...

####GameJams
It won't hurt if you participate. Some of them have forums, where you can announce your game.

1) [Ludum Dare](http://ludumdare.com/compo/)

####Digital game distribution platforms:

1) Steam.
It seems, that forums lack any special topics for developers. 
On the other hand,  there is 'Concepts in Steam Greenlight'.
Probably, you can publish your game there to get some feedback
http://steamcommunity.com/workshop/browse/?appid=765&browsesort=trend&section=concepts

2) [Humble Indie Bundle](https://www.humblebundle.com/)  
It doesn't have forums, but it's possible  to create a 'Humble Gamepage'.
https://www.humblebundle.com/developer
This is probably more suitable for finished projects. 

3) GOG

4) Desura.

####General IT- and Gaming-Devoted Communities.

International: Gamespot, Slashdot, IGN, etc.  
Hundreds of them. Sometimes they have a forum, where you can announce your creation.

Local: linux.org.ru, habr
The first one is devoted to open-source and GNU/Linux software, another is a blog platfrom for IT specialists:

####If your game runs on mobile devices:
Mobile gaming is wast and another topic in it's own.
Also, a couple of mobile-games devoted forums:

Make sure to get to markets.


Запостить сюда скриншоты с гитхаб-трафика. До и после. 
И количество посещений на каждом форуме за 3 недели. 