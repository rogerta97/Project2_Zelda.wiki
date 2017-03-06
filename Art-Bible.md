# Overall mood analysis

The end goal with the art direction of our game is creating a 2D MOBA by using the most the original graphics of Legend of Zelda: A Link To The Past we can.


## References:
![](http://i.imgur.com/NziaYNw.png)


# Playable Characters
### Creating them by taking them directly from the original game: Link
### Creating them by taking just a few parts from the original game: Ganon


*** Concept art and notes:**
![](http://i.imgur.com/NqBcdso.png)

### Creating them from scratch: Navi

![](http://i.imgur.com/skb1ZLG.png)

# Non Playable Characters

write later

# Enemies
### Neutral camps
### Boss(es)

# Items

# Map

![](http://i.imgur.com/a368B8Q.png)


# Color palette:

The color palette we're going to use is exactly the same used in the original game, with a different end result.
Since all the distinct elements of the game are included in the map within different parts of the map that are close together, the end result is a mix of all the different color palettes of tLoZ:aLttP within the same space. This is going to help the player distinguish the different parts of the map even better, which is our main goal.

* As explained in the map section, the right side is going to use lighter colors from the Open Main World tilesets, while the left side is going to use darker colors from the Overworld and Dungeons tilesets as a fast way for the players to know if they are into enemy territory or not. This color distribution and reason for it is taken from DOTA's 

![](http://genr8rs.com/static/images/Generator/Dota2/MinimapConfigGenerator/minimap.jpg)

* The playable characters, as explained in the Main Characters sections, will use primarily vibrant and distinctive colors in other for them to be distinguished easily from other units and from each other. 

_Note: In the original SNES, no more than 256 colors could be displayed at the same time (with exceptions), while in our game colors are used without restrictions. This could cause an immersion disconnection for the player if our game’s world was bigger, but it is not a real concern in a game with such a small map. Colors are needed to be used indistinctively as a tool for the player to **differentiate easily all the elements that are close together**._

# UI graphics
# Camera

Since we are using the original game's assets and we're dividing the screen in four viewports, we need to show enough elements for the player to know where they are and for them to be able to combat with other entities. After iterating a few times, we have found that the best camera for that purpose shows around 12 x 20 tiles per screen and varies depending on the screen resolution . This camera shows more or less a bit less elements than the original game's camera.

[Here's an example on the camera in movement](https://twitter.com/CatPad_Games/status/838818047934795776)



# Splash Art*

*It will only be added if there's time to make it since its not an important part of the game.

# Technical guidelines:

### Handling our assets 

The size of a tile in our game is **32x32 pixels**, which is **twice** the original resolution. This means that what is going to look as one pixel in our screen is actually a square of 2*2 pixels size.

![](http://i.imgur.com/iEuFKKv.png)

The method we will be using for resizing the spritesheets will be using this Photoshop tool:

![](http://i.imgur.com/fYGIhtV.jpg)

_Photoshop version used in the screenshot: Adobe Photoshop CS5 Extended on Windows 7, but the procedure is very similar if not equal in all Photoshop versions._

This is followed strictly when it comes to handling the **maps and props,** and not so strictly when creating the sprites of the **characters** (playable, npcs and enemies). Since characters need to be recognizable for their shape and size, following this rule strictly would sabotage our main goal with the character creation.

 When crafting the spritesheets, each element should be positioned in a 32*32 grid regardless of the type of the sprite as follows:

![](http://i.imgur.com/c0XlXSq.png)

### Creating new assets:

**Adobe Photoshop** is going to be used to modify the original assets to create new assets. They should be created as if they were being made for the original game following the artistic guidelines explained previously and resized only after the artist has finished modifying them. This procedure is to make sure that everything stays **pixel perfect** as intended.

The only asset that is not created using Photoshop is the **map**, which is created with [Tiled](http://www.mapeditor.org/). The spritesheet for the map is a tileset prepared for its use in Tiled that follows the same rules of creation as the rest of the sprites.

### Gold rule: Everything pixel perfect

The most important rule when dealing with all the game’s graphics is that they should all be always **pixel perfect**. Any sprite that is visibly non- pixel perfect in the final spritesheets is **not acceptable**.

![](http://i.imgur.com/0VEDJRe.png)

The reason why this is important is that the SNES could not show graphics that were not pixel perfect, and having non- pixel perfect graphics would break the illusion of the game being a Legend of Zelda: A Link Between Worlds.

