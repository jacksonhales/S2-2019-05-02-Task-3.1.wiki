# Src folder
## DeploymentController
The DeploymentController controls the players actions during the deployment phase.
This code file contains:
* user input for the deployment phase
* deployment of ships on the grid
* draws the deployment screen (buttons and ships)
* gives the ship name that the current mouse is over

## DiscoveryController
The DiscoveryController handles the battle phase of the game.
This code file contains:
* input during the discovery phase of the game
* Attack the location the mouse is over
* Draws the game during the attack phase

## EndingGameController
The EndingGameController is responsible for managing the interactions at the end of a game.
This code file contains:
* Draws win/lose state at the end of the game screen
* Handles any input (eg. saves high scores)

## GameController
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game
This code file contains:
* Returning current state of the game by  indicating which screen is currently being used
* Return the human player
* Returns the computer player
* Starts a new game and redraws the sceeen
* Create AI player and objects based upon settings 
* Stops old game
* redraws the game grid
* Handles attacks
* Completes deployment phase
* Handles user input
* Draws current state of game 
* Change state of game
* Sets difficulty level

## GameLogic
Opens a new Graphics Window, Load Resources, Game Loop, Free Resources and Close Audio, to end the program.

## GameResources
Contains and stores the following
* games images,
* animations, 
* fonts, and 
* audio

## GameState
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player
GameState has the enumeration of:
* Viewing Main Menu
* Viewing Game Menu
* Viewing High Scores
* Altering Settings
* Deploying
* Discovering
* Ending Game
* Quitting

## HighScoreController
The HighScoreController controls displaying and collecting high score data
- Saves data from an external file

## MenuController
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu

## UtilityFunctions
This includes a number of utility methods for drawing and interacting with the Mouse
Allows user to determine the following:
* if the mouse is in a given rectangle
* draw a field using the grid and only specified player ships
* draw the player's grid and ships
* display a message on the screen
* draw the background for the current state of game

## AIHardPlayer
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

## AIMediumPlayer
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

## AIEasyPlayer
The AIEasyPlayer is a type of AIPlayer that fires randomly with no enhanced targeting.

## AIOptions
The different AI levels.
Enumeration of:
* Easy 
* Medium
* Hard

## AIPlayer
The AIPlayer is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates(or location) and shoot at tiles

## AttackResult
AttackResult gives the result after a shot has been made
This code file:
* give result of the attack
* if ships are involved in the attack
* text description of the attack
* location of the attack

## BattleShipsGame
he BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

## Direction
The direction the ship can be oriented
Enumerations of:
* LeftRight
* UpDown

## ISeaGrid
The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
This code file:
* indicates grid changes
* provide access to the given row or column
* Mark the indicated tile as shot

## Player
Player has its own _PlayerGrid, and can see an _EnemyGrid (stores copy of the player and opponent's grids), it can also check if all ships are deployed and if all ships are detroyed. In addition this file also allows player to attack.

## ResultOfAttack
The result of an attack
Enumerations of the result of the attack:
* hit
* Miss
* Destroyed
* ShotAlready
* GameOver

## SeaGrid
The SeaGrid is the grid upon which the ships are deployed

## SeaGridAdapter
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile

## Ship
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

## ShipName
The names of all of the ships in the game
Enumerations of the ships name:
* None
* Tug
* Submarine
* Destroyer
* Battleship
* Aircraft Carrier

## Tile
Tile knows its location on the grid, if it is a ship and if it has been shot before.

## TileView
The values that are visible for a given tile
Enumerations of:
* Sea
* Miss
* Ship
* Hit

_______________________________________________________________________________________________

# Resources folder

## animations
Folder containing splash and startup animations
### startup.txt
This animation file contains the SwinGame splash screen animation. 

### splash.txt
the splash and explosion animation 
## bundles
bundles folder contains FileDialog and splash text file

## fonts
folder containing text fonts used in the battleship game

## images
Folder containing images and graphics used in the game
## panels
This folder contains a FileDialog.txt file

## sounds
folder containing sound effects for the battleship game


