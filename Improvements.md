# Changes that would help improve the game #

1. Fix all the existing bugs.
1. Allow player return to the first page/menu after game start.
1. Allows players to change their name or input their name.
1. Mute button for those player who like to play games in silent.
  
----  

# Checklist for changes made upon Legacy Codes  
  
**DeploymentController**  
    HandleDeploymentInput()  
    _! = 0_ is changed to _! = false_  
  
**DiscoveryController**  
    DrawDiscovery()  
    _! = 0_ is changed to _! = false_  
  
**EndingGameController**  
    Multiple instances of _GameController_ is reduced to 1.  
    Line 17, 18, 20, 38  
  
**UtilityFunctions**  
    IsMouseInRectangle()  
    _Point2Dmouse = null_ is changed to _Point2Dmouse = default(Point2D)_  
  
**GameController**  
    Multiple instances of _GameController_ is reduced to 1.  
    Line 20  
  
**Player**  
    Player(BattlesShipsGame controller)  
    Deleted _if(!InstanceFieldsInitialize){codes inside are deleted as well}_  
  

