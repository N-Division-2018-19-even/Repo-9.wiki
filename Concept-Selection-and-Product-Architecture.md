  ### CONCEPTUAL DESIGN
##  OBJECTIVES 

1) Entertainment 
2) Interaction   
3) Aesthetics    
4) User friendly
5) Use of standard parts
6) cost 

### WEIGHTAGE

Objectives|Weightage
----------|---------
Entertainment|8
Aesthetics|4
User-friendly|6
Use of standard parts|5
cost|4


### PUGH CHART

Objectives|Weightage|Design-1|Design-2|Design-3|Design-4 
----------|---------|--------|--------|--------|--------
Entertainment| 8 | 0| 0 |0 | datum|
Aesthetics| 4 | +| -- | -|datum|
User-friendly| 6 |-- | -|0 |datum|
Use of standard parts| 5 |-- |- |0 |datum|
cost| 4 | 0| + | -| datum|
+score| |  4|4|0| 0|
-score| |-22|-19|-16|0|
Total score| |-18|-15|-16|0|

Hence the best concept selected is: Design-4

### JUSTIFICATIONS
Design no.|objective |score given | justification
-----|-----|-----|-----
1|entertainment|0|Entertainment is same in all designs
||Aesthetics|+|it looks complicated.
||user-friendly|--|It might cause discomfort to the player when moving the joystick
||use of standard parts|--|It requires a storage outside the game to store the objects

Design no.|objective|score given|justification
----------|---------|-----------|-------------
|2|Entertainment|0|Entertainment is same in all designs 
||aesthetics|--|It is not as coulourful and pleasing to the eyes
||user-friendly|-|quick actions between user and machine cannot be guaranteed
||use of standard parts|-|It requires a storage outside the game to store the objects

Design no.|objective|score given|justification
----------|---------|-----------|-------------
|3|entertainment|0|Entertainment is same in all designs
||aesthetics|-|It is not as attractive.
||user-friendly|0|There is no much difference.
||use of standard parts|0|There isn't much difference.


Hence the best concept selected is: Design-4

### Clustering of sub-functions
![clustering](https://user-images.githubusercontent.com/41021155/53184592-550a3b80-3623-11e9-98bd-d795f52bfdd5.jpg)



### IDENTIFIED LIST OF SUB-SYSTEMS
no. | SUB-FUNCTIONS | TEAM MEMBER
---|---|---
1.|Frame|Vaishnavi D
2.|Storage and dropper| Shreedhar A 
3.|Rotating unit| Sharat H
4.|Control unit| Yamini J

### Interaction Details
 
![sub 1 new](https://user-images.githubusercontent.com/46955169/53084666-53f3e400-3527-11e9-9132-d72695722735.jpg)
The Frame encases the game and acts like the skeleton .it is responsible for the aesthetics(i.e blinking of LED lights) of the game.And it is also responsible for the background music.No data interaction is required.   

 
 
![sub 2 new](https://user-images.githubusercontent.com/46955169/53085290-8ce08880-3528-11e9-9594-98cdbcf59834.jpg)
 The object is collected from the storage into the dropper.Object is dropped onto the rotating unit.The calculation of score takes place after the object hits the target.The dropper is controlled using Joystick.

 
 
 
![sub 3 new](https://user-images.githubusercontent.com/46955169/53086611-6f60ee00-352b-11e9-95dc-5baaf0f8050f.jpg)
 The object is dropped from the storage onto the target The object Dropped is sensed and the changes are made accordingly in the scores.the changes in the score is displayed on the score board.

 
![sub4](https://user-images.githubusercontent.com/46955169/53087421-1f832680-352d-11e9-89aa-585b04591d1b.jpg)
The electrical energy supplied is converted into Mechanical energy and hence the board starts rotating.the board is encased by the frame. the object is dropped onto the board from the storage using dropper.the object when dropped is sensed and score is changed accordingly.And the same score is displayed.

### Component Hierarchy.
![component](https://user-images.githubusercontent.com/46929592/53216816-d68db800-367b-11e9-93c2-0a97a0dc49d7.jpg)
