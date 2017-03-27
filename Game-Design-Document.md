**Game Pillars:**

* Charismatic Characters : each character feel unique to play and has a different playstyle.
* Replayable : can be played lots of times without feeling bored.
* Competitive : players plays two vs two and challenge themselves.
* Frenetic Action : since game start, players fight and have relevant things to do.

Zelda Legends is a MOBA style game set in the world of The Legend of Zelda: A link to the past.

**How it’s played:**

In Zelda Legends, the players will have to convince Zelda to join their side, in order to do this, the players will have to fight between them and protect Zelda from the other team while she move to their base.

* **How Zelda works:** Zelda will appear on the top of the map once 10 min have passed. An area will appear around her, once a player enters this area, Zelda will begin walking towards the main base of the player. If an enemy player enters area while Zelda is moving, Zelda will stop, until only players of the same team are in the area. Zelda moves at a consistent speed, no matter how many players of a team are on the area.

* **Quests**: Players start receiving quests after 1 minute of starting the game. Quest have 2 minutes to be completed and a new quest will appear each 3 minutes. Both teams will share the same objective. There will be different 3 types of quests, each one will reward the first team that complete it with a permanent improvement to the quest related stat (the improvements are reflected in the bottom right part of the UI). Quest examples:
  * **SPD(Speed):** Catch 3 chickens. 5 chickens will spawn in random walkable places of the map and start running to random walkable points. The first team that catch 3 chickens will receive a permanent speed increase.
  * **Power:** Kill both enemy players. The first team that kills the other team members will receive a permanent power increase.
  * **HP (Health Points):** Clear 3 enemy camps. The first team that clears three enemy camps will receive a permanent HP increase.

* **Rupees:** Rupees is the currency in the game. Each player will have an individual number of rupees. Rupees can be used to buy items in the shop, this items will increase the player stats. There are various ways to obtain them, the easiest way is to kill enemy minions. Killing monster camps will also reward the players with rupees. 

* **Stats:** Each player will be able to choose between 3 different characters. The characters have been balanced so that they have advantages and disadvantages, all of them can win on their own, but they are better combined with one of the other 2 characters. Each character has 3 different stats:
  * HP(Health Points): Each character will start with a different number of HP. Once a player’s HP reaches 0 the player will die.

  * Power: Each character will start with a different number of power. Power affects the effect of skills.

  * SPD(Speed): Each character will start with the same amount of SPD. Speed increases the velocity of the character.

**Characters:** 

Zelda Legends will have three playable characters when released. Each character have a basic attack and 3 abilities. Each character is focused to an specific role (DPS, Tank, Support):

* **Link:** Link is the base character from the Legend of Zelda games. He is a DPS character and his abilities are based on The Legend of Zelda: a Link to the Past game:
  * **Basic Attack:** the basic attack consist in a frontal smash with the sword. Range is displayed as a rectangle with attack width and range.
  * **Sword Swing:** Link swings his sword around him and damage all nearby enemies. The range is shown as a circle with Link as centre.
  * **Boomerang:** Link shoots his boomerang. If the boomerang hits an enemy between Link and the first half of the range, the enemy receives increased damage and get stunned for 1 second. If the boomerang hits after the half of the range, does reduced damage and slow a 50% the enemy. when the boomerang reaches max range, it returns following the same path and doing reduced damage to enemies that wasn't hit before. If Link catch the boomerang, the cool down is reduced by 7 seconds. The range is displayed in 2 parts: the first half darker and the second one lighter both with boomerang width and half range height.
  * **Charge:** While pressing the ability button, Link will increase the range of the charge. When released, Link will run to target location ignoring collisions and damaging all enemies he touches. At the end of the path, Link will do a Sword Swing with increased damage. The end position is displayed darker and the area of effect lighter.

* **Navi:** Navi is a fairy that appears at The Legend of Zelda: Ocarina of Time. She is one of the most loved characters from The Legend of Zelda fans. Navi's role is Support.
  * **Basic Attack:** Navi shoots an energy ball in front of her that hits the first enemy hit. Range is displayed as a rectangle with attack width form Navi to max range.
  * **Watch Out!:** Navi heals allies around her. Range is displayed as a circle with Navi as centre.
  * **Blink:** Navi uses her magic energy to teleport a small distance in front of her. The end position is marked with a square.
  * **Hey Listen!!:** Navi attracts all enemies attention. That disable enemy players view for 3 seconds. The disable consist in a Hey Listen text that deny their view. The range is displayed as a circle with Navi as centre.

* **Ganon:** Ganon is the main antagonist in The Legend of Zelda. He is a Tank and his abilities are based on the fight versus him at The Legend of Zelda: a Link to the Past.
  * **Basic Attack:** the basic attack consist in a frontal smash with the trident. Range is displayed as a rectangle with attack width and range.
  * **Bat:** Ganon shoot a bat to target direction. The bat damage the enemies it hit and leave a fire trail. Each fire last for 2 seconds and does damage each 0,75 seconds. Range is displayed as a rectangle with attack width and range.
  * **Flame Shield:** Ganon puts a shield to himself and summon 3 fire orbs that orbit around him. If one of the orbs hits an enemy, damage the enemy and the shield absorb increase. Don't need a range display
  * **Evil Jump:** Ganaon jumps to a target position and stuns all enemies on the area. The end point and the are of effect are displayed. The end point darker than the area.

All characters have the base sprite and a recolour. If both teams select the same character, team one will use base sprites and team 2 the recoloured version. Base sprites otherwise.

**Abilities**
All abilities have a cool down time to avoid player to overuse them. This cool down depends on the ability effect on the gameplay.
To use abilities, players need to press the corresponding button as explained on controls part. When players press the corresponding button, the ability range appears on the screen to allow players to aim. Depending on the ability the range will be displayed differently. When players release the button, the character will perform the corresponding ability.

All abilities damage/heal is calculated using this formula: BD+Power*x.
 * BD: ability base damage.
 * Power: player Power stat.
 * x: multiplier to adjust power importance. Number between 0 and 2.

**Controls:**
The game is designed to be played with controller. The 4 players should have one.

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/Controller%20Scheme.png?raw=true)

* RB: Skill 1/Basic Attack
* LB: Skill 2
* RT: Skill 3
* LT: Skill 4/Ultimate

The top buttons of the controller are used for the skills, this position allows the players to easily move and aim while using the skills, without the need of moving the fingers to another position.


* Left Joystick: The Left Joystick is used for the movement of the player.
* Right Joystick: The Right Joystick is used to aim.
* Y: Y opens the map, where the player can see his/her stats and the map.
* X: X button opens the shop if player is at the spawn area.
* Pad (arrows): navigate around menus.
* A: A button select current option.
* B: close last opened menu.


**UI Design:**

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/Main%20Menu.png?raw=true)
As soon as the players start the game this will be the first screen they will see. The menu is simple and fast to navigate, is designed to be navigated with a controller. From the main menu the player is able to begin playing, access the options, or just quit the game. There is also the possibility of accessing the credits. In the options menu the players will be able to customize sound settings. Before starting the game, this menu is controlled by the player with controller 1.

![](http://imgur.com/mz7uQG7.png)
When the player with controller 1 presses Start Game, this menu will open. This menu is split into 4 different viewports, so that every player can recognize their screen. Here each player will be able to select their team by pressing either LB or RB. Once everyone has selected a team, the player with controller 1 will be able to start the character selection screen.

![](https://raw.githubusercontent.com/rogerta97/Project2_Zelda/master/Wiki%20Images/Character%20Selection.png?raw=true)
On the character selection screen, every player will be able to select a character. On this screen, players can look at character skills and stats pressing Y before selecting it. To confirm a character, the players will just have to press start. Once everyone has confirmed their selection the game will start.

![](https://raw.githubusercontent.com/rogerta97/Project2_Zelda/master/Wiki%20Images/Ingame%20UI.png?raw=true)
This is how the UI looks like in the game. The UI has been designed so that it shows the necessary information without obstructing the space needed to play, which is not much because the screen is split in 4.
At the top left corner are the number of rupees the player owns.
In the middle of the screen there's the progress bar, which shows in a clear and visual way the position of Zelda, for example, if Zelda is closer to Red Team base, Zelda´s icon on the bar will be closer to the right.
On the top right corner, there's an icon representing the mini map, when the player presses the Y button, the mini map will open(see mini map section below). On top of each character there will be a HP bar, if the character shown on screen is an allied, the bar will be blue, if it's an enemy the bar will be red. 
On the bottom right corner, there are the buffs icons. This icons represent the active buffs the player has and its percentage. 
Finally, on the middle left and middle right of the screen, there are the skills icons. Its position represents the position of the buttons of the controller, this makes it easier for the player to associate the icons on the screen with the controller.

![](https://raw.githubusercontent.com/rogerta97/Project2_Zelda/master/Wiki%20Images/Mini%20Map.png?raw=true)
Once the player has pressed Y while in-game, this is the mini map that will show up. On the mini map, players can see their stats and the map. This menu is not completely opaque, so the player can still play while the map is open.

**Map**
![](https://raw.githubusercontent.com/rogerta97/Project2_Zelda/master/Wiki%20Images/Map%20Scheme.png?raw=true)

Zelda Legends map has been designed to offer a fair experience for both teams. Its elements are:

-Team Base/s: The team bases are where the players will spawn/respawn. In each base there's a shop and a castle. If the castle gets destroyed by the enemy team, the team who lost the castle loses the match.

* **Castle:** The Castle will only be able to be destroyed when this two requirements are met: 
 * 1. Zelda has spawned.
 * 2. All the allied towers have been destroyed.

The Castle has HP, but it won´t receive full damage from player attacks, unless it is also been attacked by a minion. If no minions are attacking it, it will only receive 50% of the damage received.

* **Shop:** Players can buy different items in their base shop. The shop offers a variety of items that increase each of the stats or a combination of them. Some items can be upgraded, each player can only have 3 items.

* **Towers:** Each team has 2 towers. The towers purpose is to protect the base of each team from attacks. The towers have HP, just like players, minions and the castle, but towers will only receive 50% of the damage the players do, unless enemy minions are attacking it too. Towers will do high damage to players if they get close to its area of effect, but if possible, the tower will attack minions first.

* **Minions:** Minions will start spawning in each team base after 10 seconds have passed since the match started, then they will spawn every 30 seconds. A group of 4 minions will spawn each time. Minions will follow the main lane path until they find an enemy player, an enemy minion, or an enemy tower. Once they have found one of the three, they will try to get as close as they need to attack their target. If they find the three at the same time the priority would be: 1.Minions 2.Tower 3.Players. Minions attacks cancel the castle and towers damage reduction for 5 seconds.

* **Enemy Camps:** Enemy camps are scattered across the map. Each camp has a type of enemies, some of them are easier than others. Camps are used as quests objectives, but players can defeat all the enemies in a camp to obtain rupees. The enemies in the camps are neutral (don't attack players if they are not attacked first) and will respawn every 2 minutes if the enemies are dead.
  * **Poison Snakes:** This camp consist on 2 snakes that shoots poison to target player.
  * **Guards:** The enemies on that camp are 3 guards. They attack at melee range and follows their target for a small range.
  * **Giant Skeleton:** One giant skeleton that spins and throw bones to random directions for 3 seconds, then stops for 1 and starts again.
  * **Wizard Skeletons:** A group of 4 wizard skeletons that shoots magic bullets to the same target.

**Items:**

The shop will have 8 available items to buy. Three items that give one stat, the upgrade of these items and two hybrid items.

* Sword: Gives power. Can be upgraded.
* Shield: Increase HP. Can be upgraded.
* Boots: Allows to move faster. Can be upgraded.
* Triforce: Gives HP, power and SPD.
* Bomb: Gives a lot of Power but each time player attack have a 25% possibility to explode and damage the owner.

**Tables:**

Here are all numeric tables for entities, abilities and items.

* Entities:

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/entities%20stats.png?raw=true)

Playable characters HP is set being Link the reference. Navi has less HP since she is a support character that have usefull abilities and fits with her. Ganon is a Tank. For that reason he has more HP but less offensive attacks.

To balance Navi offesive abilities she starts with more power that the other characters.

Camps have different HP depending on the point of the game they should take importance. For that reason, the guards have less hp that the others and the giant skelleton, that is intended for half game has more HP.

Towers needs to be an obstacle in the players progress. For that, they have high HP value.

A Player kill will reward 100 rupees to the killer. Camps and minions works the same way (the one that kills the entity recieve the rupees). On the other hand, Giant Skeleton and Towers give rupees to all the team.

* Link abilities

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/link%20attacks.png?raw=true)

* Navi abilities

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/navi%20attacks.png?raw=true)

* Ganaon abilities

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/ganon%20attacks.png?raw=true)

* Minions and Towers abilities

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/minions-tower%20attack.png?raw=true)

* Camp enemies abilities

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/camps%20attacks.png?raw=true)

* Items

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/items.png?raw=true)

[Back to Home](Home)
