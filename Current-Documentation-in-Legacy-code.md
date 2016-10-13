# Current Documentation #

This details the current legacy code's documentation, specifically the TODOs and FIXME comments that can be listed here..
  
---
### Legacy Code Roles  
  

**1. DeploymentController**  
    This code controls and monitors the player's controls during the ship deployment phase. It includes selecting, deploying, rotating the ships and end the editing. The grid is also displayed for ship deployment.  
  
**2. UtilityFunctions**  
    The code used is to interact with the mouse. It also states the codes where it checks the mouse's positions.  
  
**3. GameController**  
    The code controls most of the game, managing the player's input and displaying current states of the game.
  
**4. GameResources**  
    This code loads the files within the resources folder, including images, sounds and fonts for the game.  
  
**5. GameState**  
    GameState determines and shows the screen displayed to the player.  
  
**6. HighScoreController**  
    High score for the game are collected and shown using this code. It sends and gets the highscores based on the text file.  
 
**7. GameLogic**  
    This is the code that sets up the SwinGame codes.  
  
**8. MenuController**  
    The codes handle the UI for the game which includes setting the layout as well as getting user inputs in the menus.  
  
**9. DiscoverController**  
    During the battle phases of the game, this code handles the input from the player. For example the mouse location of the player.  
  
**10. EndingGameController**  
    Codes here are to manage the screen when the game ends.  
  
  
---
### Model Code Roles
  
**1. AIPlayer**  
    It randomly deploy ships and randomly shoots at tiles.  
  
**2. AIMediumPlayer**  
    It is a type of AIPlayer. It'll try to destroy a ship when found.  
  
**3. AIHardPlayer**  
    A type of AIPlayer with increased intelligence when it finds the player's ships.  
  
**4. AIOption**  
    Codes that determines the AI's difficulty.  
  
**5. AttackResult**  
    Shows the result data after a shot is made.  
  
**6. BattleshipGame**  
    Controls main parts of the game. It ensures 2 players an their deployed ships are in the game. Also swaps turns between the players and check for destroyed ships.  
  
**7. Direction**  
    Makes sure the can be oriented.  
  
**8. SeaGrid**  
    The grid where the ships are deployed upon. Viewable via the ISeaGrid.  
  
**9. ISeaGrid**  
    Defines the Grid's read-only interface and allows players to see and attack opposing grid.  
  
**10. SeaGridAdapter**  
    Allows to change the sea grid view.  
  
**11. ResultofAttack**  
    Contains the result of an attack, including if the player misses or hit, has destroyed a ship or all of them, and the ship's location.  
  
**12. Player**  
    Player has it own _PlayerGrid and can see _EnemyGrid. Also checks ship deployment and ship status.  
  
**13. Ships**  
    Includes all the ships' information.  
  
**14. ShipName**  
    Includes all the different names of the ships in the game.  
  
**15. Tile**  
    It knows the location of the grid and what is in it, whether it is a ship and if it has been shot or not.  
  
**16. TileView**  
    Visible values of a given tile.  
  

----
  
FIXME  
  
- HighScoreController (Scores need to be updated)  
- GameController (Deployment phase regarding the ships locations)