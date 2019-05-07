## Sub system : Rotating Unit 
## Interaction Aspects 
3 | Rotating unit | - | - 
--- | --- | --- | --- 
Interation |Frame |Storage and dropper  | Control unit 
Data interaction | -- | -- | yes 
Material interaction | -- | yes | yes
Energy interaction | -- | -- | -- 
Spatial interaction | yes | -- | --

The token inserted and the IR sensor senses the token and the board starts rotating with a particular rpm.
The board is fixed o the frame. The ball that is made to fall from the dropper passes through the bard and falls on to the 
 next sub system.  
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
      analogWrite(9,100);
      digitalWrite(8,HIGH);
      digitalWrite(7,LOW);
      delay(1000);
      
    }
}
## Fabrication plan 
The board is made of acrylic sheet and has 6 holes in it . It is fixed to the frame using nylon rod. 
## Built system 
![Screenshot_20190505-120222](https://user-images.githubusercontent.com/41021155/57195231-d2302600-6f6d-11e9-8006-ff7536668dcf.png)

 
