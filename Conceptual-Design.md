### PROBLEM DEFINITION : 
Design a gaming machine to be used in shopping malls for entertainment of the children which should be entertaining , interactive , aesthetically pleasing and user friendly.The machine should not cost more than 4000rs. It's dimensions should be within 2 * 2 * 3 feet.The maximum duration of each game should be 10 seconds.The machine should be easy to handle.It should start the game when the tokens are inserted.It should indicate the beginning and the end of the Game.It should take instructions from the player through joystick and do as instructed.It should keep a track of the player's score and display the same.It should be able to upgrade to the next level of game if the player plays well. 

### BLACK BOX REPRESENTATION : 
![final bb4 0](https://user-images.githubusercontent.com/41021155/52696213-7a98a480-2f94-11e9-9c4a-11a56800da05.jpg)

### MAIN FUNCTIONS : 
* Accepting the tokens.
* Display of score board.
* controlling through joystick.
* sensing of object.

### USER INTERACTION AND SYSTEM BEHAVIOR
USER INTERACTION|SYSTEM BEHAVIOR
---------------- | ----------------
Input the token | Accepts the token.
||stores the token
||timer starts
||LED lights start blinking and background music starts.
||score board is displayed with initial score of 0.
||the board will start to rotate.
|Flow of objects | when the game starts objects flow to the claw one by one.
||The claw holds the object till it is made to drop.
|controlling through joystick | The target is aquired by the user using joystick.
||the object is made to drop when the user instructs it.
||when one object is dropped the next one enters the claw.
|sensing of the object | if the object falls on the target the score is increased by one.
||if the player goes further with successful hits then the game will be upgraded to the next level by increasing the speed of the board.
||if the object does not hit the target , it will display end of game.   
### FUNCTIONAL TREE
![tree final](https://user-images.githubusercontent.com/41021155/52793250-51127280-3093-11e9-8e67-7bce366e6838.jpg)

### GLASS BOX
![final gb2 0](https://user-images.githubusercontent.com/41021155/53017342-c4422d00-3475-11e9-84a7-56a95533ae72.jpg)



### MORPHOLOGICAL CHART
Functions | Mean 1 | Mean 2 | Mean 3 | Mean 4 
---- | ---- | ---- | ---- | ----
Storing of tokens |![untitled](https://user-images.githubusercontent.com/46929592/53071528-85a98280-3508-11e9-9d71-5dcaeb24dc83.png)  |![thv7539sda](https://user-images.githubusercontent.com/46929592/53071578-a07bf700-3508-11e9-8b8a-37748c3f2024.jpg)  |![thq04638zt](https://user-images.githubusercontent.com/46929592/53071587-a7a30500-3508-11e9-8e39-b7245b7132cc.jpg) |![th91nl6ex4](https://user-images.githubusercontent.com/46929592/53071722-16805e00-3509-11e9-90c6-acaaef212c43.jpg)
|Control of Dropper|![thdnhp1uf0](https://user-images.githubusercontent.com/46929592/53072543-66f8bb00-350b-11e9-97dc-3a8ddad78941.jpg)|![untitled](https://user-images.githubusercontent.com/46929592/53072555-70822300-350b-11e9-9f55-af7a47bcb6c0.png)|![thqsvb7uku](https://user-images.githubusercontent.com/46929592/53072567-74ae4080-350b-11e9-803c-d6276bd9d3b8.jpg)|![th6ezbb5xg](https://user-images.githubusercontent.com/46929592/53072660-d53d7d80-350b-11e9-8b1e-97c7a203c3b9.jpg)
storing of objects |![th6x19r3yj](https://user-images.githubusercontent.com/46929592/53071927-a45c4900-3509-11e9-9222-bf4dae2b3a44.jpg)  |![thwcdbnqrw](https://user-images.githubusercontent.com/46929592/53071954-bb02a000-3509-11e9-85cc-5790c18e5084.jpg) |pipes|   
|Dropper|![th1kmwr1s5](https://user-images.githubusercontent.com/46929592/53073107-1f732e80-350d-11e9-99bd-ad0f82305471.jpg)|![thmt9hrwzh](https://user-images.githubusercontent.com/46929592/53073149-3a45a300-350d-11e9-93f2-7450e8797b9f.jpg)|![tho3kxxn4w](https://user-images.githubusercontent.com/46929592/53073144-3580ef00-350d-11e9-9c07-9d8bea125189.jpg)|![th21xiegch](https://user-images.githubusercontent.com/46929592/53073253-885aa680-350d-11e9-8b2f-21a7fc187d87.jpg)


### DESIGNS

* Design 1 : 






![design 1](https://user-images.githubusercontent.com/41021155/52801371-b53d3280-30a3-11e9-92d7-6ec955de264b.jpg) 

* Design 2 : 





![design 2](https://user-images.githubusercontent.com/41021155/52801422-d00fa700-30a3-11e9-8e72-49fe1d788e6e.jpg)

* Design 3 : 





![desing 3](https://user-images.githubusercontent.com/41021155/52801387-be2e0400-30a3-11e9-9c38-3b8fbddae531.jpg)

* Design 4 : 





![desingn 4](https://user-images.githubusercontent.com/41021155/52801920-e5390580-30a4-11e9-9cf7-049639b3e9bf.jpg)








