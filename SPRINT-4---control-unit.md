## Sub system name : CONTROL UNIT 
## Interaction aspect details 
When the ball is made to fall by the user if it falls through the hole and the push buttons gets pressed and the score is increased by 1.
If the ball does not fall through the hole then no points get increased.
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
