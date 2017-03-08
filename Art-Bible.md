# Overall mood analysis

The end goal with the art direction of our game is creating a **2D MOBA** by using the most the original graphics of _Legend of Zelda: A Link To The Past_ we can. 
We will be creating new assets to support what we could be lacking in original graphics, but never remaking something if we can find an original game equivalent that serves the purpose needed.

The reason why original graphics have such a high priority is because we're targeting the game to both MOBA and Zelda fans. 
* For the MOBA part, we're already creating the feeling needed by using the elements we've got in order to support our gameplay.
* Nevertheless, conserving the feeling of a Legend of Zelda game is trickier, since we need to appeal to the retro feeling of the original game. This means that all animations and graphics should be replicated almost identically, and new animations and sprites will have to strictly follow the same rules that the original sprites have been built upon.
Any animation or sprite that feels even a little different than how it would be in the original will automatically disconnect the player's retro feel and help in disengaging them from the game, so this should be followed strictly.

[Archive of all the sprites and art resources that will be taken from the original game](https://www.spriters-resource.com/snes/legendofzeldaalinktothepast/)

## References:
![](http://i.imgur.com/cwqTEs4.png)


# Playable Characters

## To consider:
### Colors:

The three main players we're intially adding to the game are all based on a **primary light color**, the three of them following a **triasic color palette** (Link is Green, Navi is Blue and Ganon is Red).

![](https://s-media-cache-ak0.pinimg.com/originals/78/36/15/783615c70f06d524f60dc1ca6c2ad60b.jpg)

This color combination makes for very varied, vibrant and attractive colors. We want our rooster to feel varied and make the player want to play all the characters, and an attractive color palette will make all the characters look nice together.

If more playable characters are added, they should be following a similar color rule and **cannot be using the same color palette as an already existing character**.

This rule is broken for the secondary color of the players. Each playable character is going to have a primary color palette for the first person that picks them, and will have a second set of colors if it is picked by the other team. This makes players be able to diferentiate an enemy from an ally.

The three characters's secondary colors intially added to the rooster are going to be the opposite colors of each. This means that we'll have magenta for Link, yellow for Navi and cyan for Ganon.

### Shapes:

Since characters need something more than just colors to be easy to differentiate (because **colors are going to be repeated** eventually and because **color blind players** need to be able to play without disadvantages), each character needs to have a distinct shape to make them be very obviously different from the others. In the following sections there's examples for the shape approach taken for each intial character.

### Directions:

Another golden rule playable characters and all characters need to follow is that is has to be clear which direction they're facing in other for other players to be able to predict the enemy moves and dodge or attack them in consequence. It is what makes the player feel **control**.

This will be achieved with distinct elements in each character that can be read for getting the direction of the sprite easily. Examples will be written below.

### Animations:

For the playable characters, the animations needed are:

* Side walk
* Front walk
* Back walk
* Base attack
* Ability attack 1
* Ability attack 2
* Ultimate attack

### Creating them by taking them directly from the original game: Link

The fastest way to add a player to the rooster is taking a game entity that has all the animations needed and prepare the spritesheet. This is a condition only covered by Link.

![](http://i.imgur.com/XK0vH5h.png)

Link's abilities are based on the original game's abilities, which means that link needs to feel agile, small and precise.
The original game's approach to giving Link this feel is making his sprite look like every element of link is packed in a small package, and the elements that serve as a distinction to differentiate his sprite from others are his shield, his hat and his ears. These elements are also used to indicate direction.


### Creating them by taking just a few parts from the original game: Ganon
![](http://i.imgur.com/PPE0Hrc.png)

Another way of making new playable characters is taking a character already existing in the original game and making the animations that are missing. Those will be done using the original sprites as references and recicling as many parts of the sprite as it is humanly possible. The end goal is for it to look just as if it was original.

Ganon's abilities are more tank-based, which make ganon look heavy and tough, but not as damaging as Link's.
The original game's approach to giving Ganon this feel is making his sprite look bigger than most of the other character's sprites, as well as giving his design pointy elements (The shoulder pads and his weapon) and a round-square shape. The elements in his design used to indicate direction and when he's going to perform an action are his arms, his cape and his necklace.

* Concept art and notes on how the new sprites will be done:
![](http://i.imgur.com/NqBcdso.png)

### Creating them from scratch: Navi

Creating sprites from scratch is not encouraged since it takes years for artists to be able to emulate perfectly a style without tons of references, but can be done. To make our job easier, we have chosen a character that is very popular thorough the zelda series, with a hard to mistake shape and few details.

Primary and secondary colours:


![](http://i.imgur.com/zVJTGa8.png)
* Concept art:
![](http://i.imgur.com/skb1ZLG.png)

In the concept art, we're trying to get the elements that could indicate direction (the central glow and the wings) in order to create understandable sprites. The body of Navi can be done by recycling glow particles on the original game, but the wings will have to be made from scratch and iterated as much as it is needed in order for them to look perfect.

# Non Playable Characters

For now, there's only one playable character: Zelda

She is handled just as if she was a playable sprite. Since her appearence means that the endgame is near and she's the most important element of the game to win, she will be different from other sprites by having a yellow outline. This color is both the iconic Legend of Zelda color for the most powerful elements of the games (the triforce and royalty) and a color that really stands out inside the game.

![](http://i.imgur.com/x3fXC3f.png)

# Enemies
### Neutral camps and Bosses

Neutral camps do not have any differentiation from the original enemies of the game. They are smaller and should look dangerous, but not too harmful by making them look smaller than the regular playable character.
Minions are treated the same way.

If it is a quest objective to kill certain minions, they will appear highlighted just like Zelda, but in red.

Bosses will only be treated different in the sense that since they should be more powerful and hard to kill, they will always look bigger. Size is the indicator the game uses to tell you how powerful a unit is.

# Items

The items will be taken directly from the game, but changing the color of the sprite in order for the purpose of such object to be more intuitive. For example, an object that increases your attack will be colored red, and one that increases your life will be colored the same color as your health bar (blue, for colorblind people)

Example:

![](http://i.imgur.com/GNmaS5i.png)

# Map

The map (and its tiles) is organized in the following sections:

* Spawn areas: With different tiles for each areas. This is not reflected in the first iteration of the map.
* Right area: It's made by using the tiles found in the **Overworld**, or dark world. It has a darker, evil feel.
* Transition area: The part in which areas intersect in the middle. New tiles will be created in order for this section to look better merged together if there's time for it, but it is not prioritary in order for both parts of the map to look as if they're merging together.
* Left area: It's crafted with the tiles of the normal map of the game and the forest. It is the "light", or opposite version of the other side of the map.
* Spawns: These do not look different without enemies on, but generate the walkable and non-walkable parts of the map.
* Central lane: The lane in which the creeps will spawn and in which the destroyable buildings will be found. Most fights will occur there, so it's free from obstacles.

![](http://i.imgur.com/a368B8Q.png)

First iteration of the map:

![](http://i.imgur.com/6IUEF7h.png)


# Color palette:

The color palette we're going to use is exactly the same used in the original game, with a different end result.
Since all the distinct elements of the game are included in the map within different parts of the map that are close together, the end result is a mix of all the different color palettes of tLoZ:aLttP within the same space. This is going to help the player distinguish the different parts of the map even better, which is our main goal.

* As explained in the map section, the right side is going to use lighter colors from the Open Main World tilesets, while the left side is going to use darker colors from the Overworld and Dungeons tilesets as a fast way for the players to know if they are into enemy territory or not. This color distribution and reason for it is taken from DOTA's 

![](http://genr8rs.com/static/images/Generator/Dota2/MinimapConfigGenerator/minimap.jpg)

* The playable characters, as explained in the Main Characters sections, will use primarily vibrant and distinctive colors in other for them to be distinguished easily from other units and from each other. 

_Note: In the original SNES, no more than 256 colors could be displayed at the same time (with exceptions), while in our game colors are used without restrictions. This could cause an immersion disconnection for the player if our game’s world was bigger, but it is not a real concern in a game with such a small map. Colors are needed to be used indistinctively as a tool for the player to **differentiate easily all the elements that are close together**._

# UI graphics

The UI will be done by using as many sprites from the original UI as possible.
[Here's the UI spritesheet](https://www.spriters-resource.com/snes/legendofzeldaalinktothepast/sheet/82158/)

The elements of the UI need to be able to be seen and understood in small viewports, so they should include little to no details and use primarily black, white and yellow.

The UI's arragnement is featured in the [UI Document](UI).

# Camera

Since we are using the original game's assets and we're dividing the screen in four viewports, we need to show enough elements for the player to know where they are and for them to be able to combat with other entities. After iterating a few times, we have found that the best camera for that purpose shows around 12 x 20 tiles per screen and varies depending on the screen resolution . This camera shows more or less a bit less elements than the original game's camera.

[Here's an example on the camera in movement](https://twitter.com/CatPad_Games/status/838818047934795776)


# Splash Art*

*It will only be added if there's time to make it since its not an important part of the game.

The splash art will be done, if done, taking inspiration on MOBA's splash illustrations (dark and colorful epic looking illustrations of warriors that look war-ready) and in the most popular Zelda fanart, which is usually imagery of the same nature.

Splash art concept art, without background

![](http://i.imgur.com/8o4xNXd.png)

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


### Naming and organizing our assets:

Spritesheets will be named **(TypeofSpritesheet)_Spritesheet**
For example, Link's spritesheet should be named Link_Spritesheet, and the items spritesheet would be Items_Spritesheet.

* Playable characters sheets: They will be organized in the same order for all the animations, since they all share the same number of abilities, and they will have double sprites for the secondary color.

* The map spritesheet will be organized by tiles, and the tiles will be organized by the different areas the map contains.

* The rest of the spritesheets will be organized by type of entity or object.

[Back to Home](Home)