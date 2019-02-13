### PROBLEM DEFINITION : 
Design a gaming machine to be used in shopping malls for entertainment of the children which should be entertaining , interactive , aesthetically pleasing and user friendly.The machine should not cost more than 4000rs. It's dimensions should be within 2 * 2 * 3 feet.The maximum duration of each game should be 10 seconds.The machine should be easy to handle.It should start the game when the tokens are inserted.It should indicate the beginning and the end of the Game.It should take instructions from the player through joystick and do as instructed.It should keep a track of the player's score and display the same.It should be able to upgrade to the next level of game if the player plays well. 

### BLACK BOX REPRESENTATION : 
![](![final bb4 0](https://user-images.githubusercontent.com/41021155/52696213-7a98a480-2f94-11e9-9c4a-11a56800da05.jpg))

### MAIN FUNCTIONS : 
* Accepting the tokens.
* Background music and glowing of LED lights. 
* Following the instructions given using joystick.
* Display of score board.

### USER INTERACTION AND SYSTEM BEHAVIOR
USER INTERACTION|SYSTEM BEHAVIOR
---------------- | ----------------
Input the token | Accepts the valid token and stores.
||Timer starts 
||Indicates the beginning of the Game.
||Displays Zero on the score board as initial score.
||Board starts rotating 
|Movement Of the board|Collects the sack
||drops the sack
||If the sack hits the target,it should sense and score gets increased by one.else displays the end of the game 

### FUNCTIONAL TREE
![](![tree f1](https://user-images.githubusercontent.com/41021155/52694390-92b9f500-2f8f-11e9-8bcc-99fcc6e1f5d0.jpg))






