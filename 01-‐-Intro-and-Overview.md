# Hello!

If you are reading this, you are probably a retro game collector looking
for software to manage your collection. I'll do my best to help you with
installation and explain how to use the application.



## About the Application

I originally made this application for myself, based on how I manage my
own collection. I tried to make it flexible enough, but I'm sure there
will be things that don't fit perfectly with your setup. If that
happens, please create an issue. Maybe your way is better than mine, and
we can work toward a middle ground that fits everyone.


## The Core Idea

The logic and aim are simple: we have games in our collection, and we
want to know **where everything is** as well as **what games we own**.
We also want to manage patches, save files, screenshots, and other files
related to each game.

For example:\
- We have a shelf.\
- It has two boxes on it.\
- The first box has *FIFA 96* and *FIFA 97*.\
- The second box has *NBA Live 96*, *NBA Live 97*, and *NBA Live 98*.

In this case, our library would look like this:

    FIFA 96: Shelf > Box One > Order: 1
    FIFA 97: Shelf > Box One > Order: 2
    NBA Live 96: Shelf > Box Two > Order: 1
    NBA Live 97: Shelf > Box Two > Order: 2
    NBA Live 98: Shelf > Box Two > Order: 3

This way, we know exactly where each game is.


## Metadata and Custom Games

Game metadata comes from the **IGDB API**, so most of the time you won't
need to enter much manually. The main fields you may want to set are:\
- **Location**\
- **Tags**\
- **Condition**\
- **Order**

These are all optional. If you don't care about location and just want
to track what games you have, the application will still work fine.

However, the **Library Health** feature may flag games without
locations, tags, etc. I'll explain this in more detail in the **Adding a
Game** section.

If a game isn't found in the IGDB database, you can use **Add Custom
Game** to enter the information manually.
