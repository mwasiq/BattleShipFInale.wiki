Welcome to the BattleShipFInale wiki!

#List of functional issues currently known
1.	Button sprites for ship placement not correctly positioned
2.	Ships disappear if place on the wrong location in board setting phase
3.	Sometimes end of game screen is not displayed
4.	Ran into an error where the AI was missing the smallest 1-tile ship

#List of Code Files and Summary 
##Source Files:
1.	DeploymentController controls the player’s actions during the deployment phase. E.G. Setting Ships on the board

2.	DiscoveryController Handles the battle phase

3.	EndingGameController responsible for managing the interactions at the end of a game.
i.	Drawing End Screen
ii.	Deciding the winner
iii.	Deciding whether to play again or quit

4.	GameController responsible for controlling the game, managing user input, and displaying the current state of the game.
i.	Starts and ends the deployment phase
ii.	Updates the game after each move
iii.	Updates the graphical representation of the game state and displays it
iv.	Checks whether player chooses to quit to main menu
v.	Prompts for user input
vi.	Checks for end of game

5.	GameLogic Opens a new game window

6.	GameResources Gets the images and sounds loaded as required for certain actions

7.	GameState represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

8.	HighScoreController Controls displaying and collecting high score data.Name and scores are recorded and classified

9.	MenuController handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

10.	UtilityController includes several utility methods for drawing and interacting with the Mouse.
e.g. Location, click input, etc.
 
##Model Files:
1.	AIHardPlayer type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

2.	AIMediumPlayer type of AIPlayer where it will try and destroy a ship if it has found a ship

3.	AIOption
a.	The different AI levels and a summary

4.	AIPlayer type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. Superclass of the other AI classes

5.	AttackResult gives the result after a shot has been made

6.	BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players

7.	Direction- The direction the ship can be oriented in.

8.	ISeaGrid defines the read-only interface of a Grid. This allows each player to see and attack their opponents grid.

9.	Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

10.	ResultOfAttack The result of an attack action

11.	SeaGridnGrid upon which ships are deployed

12.	SeaGridAdapter Hides the AI grid under sea tiles

13.	Ship A Ship has all the details about itself. For example, the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

14.	ShipName The names of all the Ships in the game

#Possible resources to convert VB.NET to C#
1.	http://www.carlosag.net/tools/codetranslator/
Upload a VB.NET file and it will auto convert it to a C# format code file.

2.	http://www.developerfusion.com/tools/convert/vb-to-csharp/
Experimental online conversion tool found on the StackOverflow Forums. First to support Bulk Conversion

3.	http://vbconversions.com/
A website specialized in converting VB.NET files to other languages including but not limited to C#
