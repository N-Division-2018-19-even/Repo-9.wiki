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
The user will control the dropper using a mobile app specifically built for this.
When he/she presses on 'DROP' the ball will be pushed forward. And when 'BACK' is pressed the piston comes bac to its original position.

## Fabrication plan  
PVC pipes of different lengths are used to make the dropper. T-shaped connector and 90 degree elbow.

## Built sub system
