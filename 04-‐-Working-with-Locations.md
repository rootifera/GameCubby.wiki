Now that you've set your credentials, I assume you've found the
**Login** button at the top right of the page and successfully logged
in.

**Locations** is one of the most useful features of this
application---at least for my use case. It's flexible and works with a
parent--child logic. Here are some examples:

Let's say you have a CD Tower, something like this:

<img src="https://i.gyazo.com/98c905ece4681d2d80791e30bfa46807.png" height="400">

Here, you can create a top-level location called **CD Tower**, and then
each compartment can be added under it. You can name them however you
want. I have one of these, and I numbered the compartments. So when I
search for a game in the CD Tower, I get something like:

    CD Tower > 03 > Order: 6

That means the game is in the CD Tower, 3rd compartment, 6th game from
the top.

You can add unlimited\* layers into this system. For example, if you
have a cupboard, multiple shelves in the cupboard, then on the shelves
multiple boxes, and inside those boxes even more boxes, you could end up
with something like:

    Cupboard > Shelf 03 > Box A > Container B > Smaller Box 7 > Tiny Box 13 > Left Partition > Order: 2

This is entirely possible---but you need to decide whether it's
practical.

I'm using an IKEA **Kallax 5x5** to store most of my games. Here's a
sample picture of the Kallax and how I named the partitions:

<img src="https://i.gyazo.com/53e395463615779def985ae326eb5d2a.png" height="400">

In this setup, a game's location might look like:

    Kallax > 1 > A > Front > Order: 3

For jewel cases, I use **Front Right/Left** and **Back Right/Left** so I
can use the space more efficiently.

## Managing Locations

You can use **Admin Menu → Location Manager** to customise your
locations.

![alt](https://i.gyazo.com/dcb270cc3e54c0ab6b09ad19c40bdf57.png)

**Location Picker** is the main navigation function for choosing where
to add a top or child location. If you don't select any location, you're
creating a top-level location (e.g., a bookshelf, cupboard, CD tower, or
Kallax). If you store things in different rooms, the top-level could
also be a room, like *Room A, Room B, Basement, Game Room 3*, etc. It
all depends on how you manage your storage.

![alt](https://i.gyazo.com/4dfcaf4271113bfa966d74a4f3cd6396.png)

Once you've created your top-level storage, you can select it and then
create storage units inside. As mentioned above, you can add as many
layers as you like---you just need to add them in order.

![alt](https://i.gyazo.com/9d904dd214150e6e8c7b6814cd8681bd.png)

Here you can see: I created **CD Tower**, then selected it and created
**01** and **02**. Then I selected **02** and created **A** under it.
Next, I selected **A** and created **Box 1**, and finally I selected
**Box 1** and created **Container 4** and **Container 5**.

-   **Renaming** a location is easy: select the location, enter the new
    name in the *Rename* section, and save.\
-   **Deleting** a location is more restricted: you can't delete a
    location if it has child locations or if games are assigned to it.
    You'll need to clear or reassign the game locations first.

This brings us to the next feature.

## Bulk Change Location

This tool lets you move a group of games from one location to another.
Select the **source location** (for example `CD Tower > 01`), then
select the **target location** (for example `Kallax > 5 > D > Front`),
and click **Migrate Games**.

This will move all games from the source to the target location. You can
use this for bulk moves or, if you want to delete a location, to
temporarily move games without losing their order, then migrate them
back into your new setup.

![alt](https://i.gyazo.com/b31b5ea295f4d1ef47739642156b3104.png)
