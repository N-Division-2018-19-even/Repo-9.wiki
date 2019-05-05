## Sub system : Rotating Unit 
## Interaction Aspects 
The token inserted and the IR sensor senses the token and the board starts rotating with a particular rpm.
## Program
void setup() {
  pinMode(6,INPUT);
  pinMode(7,OUTPUT);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  Serial.begin(9600);
  s.attach(3);

}

void loop() {

    char d=Serial.read();
    int pos=0;
    if(digitalRead(6) == 0)
    {
      Serial.println("hi");
      analogWrite(9,83);
      digitalWrite(8,HIGH);
      digitalWrite(7,LOW);
      delay(1000);
      
    }
}
## Fabrication plan 
The board is made of acrylic sheet and has 6 holes in it . It is fixed to the frame using nylon rod. 
## Built system 

 
