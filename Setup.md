![BuildBattle Setup](https://i.imgur.com/UHy1DFL.png)
# Installing plugin to your server:
1. Download **latest version** of PRO BuildBattle **[here](https://www.spigotmc.org/resources/49587)**
1. Open **BuildBattle.zip** and extract **BuildBattle.jar** to _/plugins_ folder of your Minecraft Server
1. **Restart** the server

* _No other required **dependencies**!_
* _This plugin will work only on servers with **Java 8** and above!_
# Arena Setup:
Arena settuping is **trivial** for each arena. If you want to setup arena _game length_ and other variables such as _MySQL_, _BungeeCord_, check out _config.yml_ ! If you want to edit _Themes_, check out _themes.yml_!

* Create arena with **/bb create <arena_name> <solo/team>**
* Set arena lobby location with **/bb setlobby <arena_name>**
* Give yourself a Plot Selection Wand by **/bb pos** for plot selection
* Create as many build plots as you want with **/bb addplot <arena_name>**
* If you made a mistake with adding build plots, simply do **/bb delplot <arena_name>**
* _(Optional)_ Create **arena sign(s)** like this:

1. [bb]
1. <arena_name>

* _(Optional)_ If you want to create **Auto-Join sign(s)**, create them like this:

1. [bb]
1. autojoin
1. _(Optional)_ <solo/team>

* _(Optional)_ If you want to create **Spectate sign(s)**, create them like this:
1. [bb]
1. spectate
1. <arena_name>

* Just for safety, **reload** plugin by doing **/bb reload**