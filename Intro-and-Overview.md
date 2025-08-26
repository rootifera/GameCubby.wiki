Hello!

If you are reading this, probably you are also a retro game collector looking for a software to manage your collection. I will do my best to help you with the installation and understanding how to use the application. 

First of all, I made this application for myself and it is based on how I manage my own collection. I tried to make it flexible enough but I'm sure there will be things not fitting perfectly to your plans. If that happens please create an issue, maybe your way is better than mine, we can look into a middle ground which works for everyone. 

Let's talk about the application itself. The logic and the aim is simple, we have games in our collection and we want to know where everything is as well as what games we own. For example, We have a shelf and it has two boxes on it, first box has FIFA 96 and 97. The second box has NBA Live 96, 97 and 98

In this case we would have our library showing:

FIFA 96: Shelf > Box One > Order:1\
FIFA 97: Shelf > Box One > Order:2\
NBA Live 96: Shelf > Box Two > Order:1\
NBA Live 97: Shelf > Box Two > Order:2\
NBA Live 98: Shelf > Box Two > Order:3\

This way we exactly know where a game is. The game metadata is coming from IGDB API, so mostly you will not need to enter a lot of data manually. Mainly the location, tags, condition and the order. These are all optional, if you don't care about the location but you just want to know what games you have, this will still work. Although, you'll see Library Health would complain about games without locations, tags etc. I will give you more details in Adding a Game section. If the game has not found in the IGDB database, you have an option to use Add Custom Game and enter the game information manually. 