# Sub system - 2: DROPPER AND STORAGE
## Program
 #include<Servo.h>
 Servo s;

 void setup() {
   Serial.begin(9600);
   s.attach(8);
 }
 void loop() {
    char d=Serial.read();
    int pos=0;
    if(d=='1')
    {
      pos=100;
      s.write(pos); 
      Serial.println("drop");
     } 
     if (d=='2')
     {
        pos=0;
        s.write(pos); 
        Serial.println("back");
     }
 }


## Interaction aspect details 
2 | Storage and dropper | - | - 
--- | --- | --- | --- 
Interation | Frame | Rotating unit | Control unit 
Data interaction | -- | -- | yes 
Material interaction | -- | yes | yes
Energy interaction | -- | -- | -- 
Spatial interaction | yes | -- | --

The user will control the dropper using a mobile app specifically built for this.
When he/she presses on 'DROP' the ball will be pushed forward. And when 'BACK' is pressed the piston comes bac to its original position. The dropper is fixed on the frame.The ball falls from this sub system to the rotating unt and also to the control unit.

## Fabrication plan  
PVC pipes of different lengths are used to make the dropper. T-shaped connector and 90 degree elbow.

## Built sub system
![IMG_20190503_141425217](https://user-images.githubusercontent.com/41021155/57194377-f6870500-6f63-11e9-9931-404e7c6ef1cb.jpg)

