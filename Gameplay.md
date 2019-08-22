# Game Play

A guide on rules and mechanics of each stage of play.

### Game Start

At the start of the game, the player will have a clean field and 4 ships (one each of 2, 3, 4 and 5 unit ships). The player must place these ships in positions of their choice on the field for the game to start. Random chance will decide if the AI opponent or the player will go first.

Players cannot overlap ships in spaces, all of their ships must be placed on the field for the game to begin.

### Play begins

If the player goes first, they begin by selecting a grid reference (eg. F3) that they think the AI may have occupied with one of their ships. The AI will do the same if it goes first, random selecting a tile as their first move. Assuming the player goes first:

If the selection was correct (eg. the opponent's 3 unit ship does take up F3), the player is notified of a 'hit' and the grid is marked to reflect a hit.

If the selection was incorrect (eg. the opponent has no ships that occupy F3), the player is notified of a 'miss' and the grid is marked to reflect a miss.

Regardless of a hit or miss, the opponents turn immediately follows, with the same loop of selecting a grid reference -> being notified of 'hit' or 'miss', and swapping back to the player. 

You cannot call more than one reference in your turm and attempts to select a space already marked 'hit' or 'miss' will be blocked.

### Sinking a Ship and the Win Condition

When a ship has been 'hit' in all spaces it take up, the ship is 'sunk'. When all ships on either side have sunk, play ends and the player with remaining ships wins the game.

There is no way to draw or stalemate, turn number is not limited artificially but since each new selection must target a unique space there is maximum amount of turns the game can take to complete.