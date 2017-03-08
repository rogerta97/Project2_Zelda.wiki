##Flow diagram

In this diagram squared shapes stand for screens, rounded shapes are representing the buttons, if a screen conects a button means that the button is inside the screen.

![](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/New%20Getting%20Started%20with%20UML.png?raw=true)

##Main menu

![](http://i.imgur.com/NoVGuLB.png)

As game controller is a must in the game, Triforce icon will be used as a button selector and buttons will be displayed in the middle of the screen for giving them visibility, the title will be accompanied with a big Triforce icon. 

* **Start game:** will take the player to the team selection screen. 
* **Options:** when clicking there the player will be capable of adjusting settings as disable
* **Credits:** all the team members will show with its team responsibility. 
* **Quit:** will end the game execution. 

When clicking options the next screen will be displayed, in which you can able or disable them clicking the 'X' button: 

![](http://i.imgur.com/t84GBIf.png)

##Team selection

![](http://imgur.com/mz7uQG7.png)

The screen will be split into 4 viewports, 4 game controllers will be shown in the middle of the screen, giving them different colors will help the player to realize which is his/her controller without using numbers, the player will be able to move its controller using the joystick, once the player controller is inside some viewport controller the player will be able to move the viewport controller right or left using LB and RB, depending on which team he/she wants to go. 

That structure gives more freedom to the user since he/she will select not just the team, but the viewport where he/she wants to play.  

##Character selection 

![](http://i.imgur.com/UVKo2RQ.png)

When selecting a character, 3 cards will appear containing a sprite of each character and its name, the biggest one will be displayed in the middle an is the one that the player is selecting, the player will be able to swap cards using the arrows, when he is done pressing start will select the player definitely. 

## HUD

The game will keep the minimum of the elements constantly displayed in order of head off the player the less possible:

![](http://i.imgur.com/w7naviG.png)

* **Rupees:** they will appear on the left-upper corner constantly, the player will need to keep track on how much money he/she has, moreover, it is a number constantly changed, that position will help the player to keep track of them with no disturbing the field of view. 


* **Progress bar:** it is the biggest object since it represents the main objective of the game, it has a centered position on the upper edge of the screen since it is the point more perceptible to the eye, from the princess to the left the bar will be blue, and will be red from the princess to the right, choosing those colors we avoid that the problem of persons who suffer of daltonism. 

 
* **Map & Stats:** it is on the upper-right part of the scene, in this position the UI element is not so disturbing, the player will open the map using Y button that is on the upper part of the pad buttons. 


* **Quests:** they will appear on the bottom-right part of the screen, making them visible by the player and they are not representing the quest itself but, the abilities that those can give to the character, that is the most important part. 
Abilities: the shape that the buttons have is because they are imitating the controller triggers, so this is the why of its position too, each ability is assigned to each trigger, in that way the player will be always capable to press each button at anytime without wasting any time. After using one ability the button will lose its color and the countdown will appear in the middle of it, at the same time the color will start appearing from bottom-up, when it has full color the counter will be 0 and the ability will be ready to be used again. 



* **Life:** is displayed at the top of the character's head so the player will always keep in mind the life he/she has, in that way the player will choose between one tactic or another one. In battle, it is a stat constantly in change so player would not like to look away from the character while he/she is in battle, the reason why it's a bar is that heart is a too big unit to make a MOBA with, we can not display 50 hearts at the head of the player. 

## Minimap & Stats screen

![](http://i.imgur.com/izRADIZ.png)

This menu will appear while the player is pressing the Y button, when pressing, a window (that will have some opacity in order for the players to see what is happening in the game) will appear in the viewport of the player pressing the button, this window will contain the minimap with all its key places highlighted ,the main core stats that the player will have to take care of and the items the player has, those main stats are: HP, damage, magic power and move speed. 

## Stats screen

![](http://i.imgur.com/38IZjWi.png)

This will be the last screen showed to the player, so all data from each player will be gathered during game time and will appear at this moment in order to help the player know how he/she played, a classification will be also done. All kills, deaths, minions (referring to minions that the player has killed), and towers (referring to towers that each player has killed) will be numbered since they are quantifiable measures, on the other hand, items will be imaged because the human brain remembers shapes easily, it would be hard to relate each name with each item!


[Back to Home](Home)