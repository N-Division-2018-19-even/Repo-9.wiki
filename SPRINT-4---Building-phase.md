## Sub system name : CONTROL UNIT 
## Interaction aspect details 
4 | Control unit  | - | - 
--- | --- | --- | --- 
Interation | frame | Storage and dropper | Rotating unit
Data interaction | -- | yes | yes 
Material interaction | -- | -- | yes
Energy interaction | -- | -- | -- 
Spatial interaction | -- | -- | --

When the ball is made to fall by the user if it falls through the hole and the push buttons gets pressed and the score is increased by 1.When the IR sensor senses the token the board starts rotating. The input given from the user is passed to the servo motor fixe to the dropper and it moves according to the instructions.If the ball does not fall through the hole then no points get increased.
## Program
void setup() {
  pinMode(6,INPUT);
  Serial.begin(9600);
  

}

void loop() {
  
    int points=0;
    while (points < 100)
    {
      if (digitalRead(6) == 1)
      {
         points=points+1;
      }
      Serial.println(points);
      delay(100);
    
    }
      Serial.println("\n");
    
}
## Built system 
![Screenshot_20190505-120407](https://user-images.githubusercontent.com/41021155/57195382-57680a80-6f6f-11e9-9104-26f25a5d4991.png)
