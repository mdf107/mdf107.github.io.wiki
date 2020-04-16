### Maxim Fisher
### Professor Rodriguez
### Physical Computing
### April 15, 2020

# Project 2 Ping Pong Pop A Shot

## Description: 
I chose to construct a mini Pop-A-Shot game using household items given our current circumstances.  The initial plan was to utilize the swivel function of the Arduino code and a 3D-printed “arm” to make the game harder.  Due to the absence of a 3D printer and sufficient pieces to implement the Arduino physically, I was only able to physically build the Pop-A-Shot game.  

## View all of this project's images, videos, and assets [here](https://drive.google.com/drive/folders/1ctyluEmcLsBg7eLyfI1NdNU_DY0IGsnp?usp=sharing)

## The Build:
1. First, using a knife, I created the base of the project by cutting wedges of the box

1. Next, using a strip of cardboard, I fashioned the rim and fastened it to the backboard with staples.

1. Next, using staples, double-sided tape, and a knife, springs from pens, and plastic spoon I built the spring mechanism to propel the ping pong ball at the rim.

1. Had I had a working Arduino with the desired 3D printed arm, I would have used double-sided tape to place this beneath the rim so that the rotating arm could challenge the player’s shot. The arm would fit into the 8.8mm hole on the servo horn and extend vertically upward where it would widen into a paddle shape. 

## Code (Inputs/Outputs):
// Include the Servo library

#include <Servo.h>
 
// Declare the Servo pin
 
int servoPin = 3;
 
// Create a servo object
 
Servo Servo1;
 
void setup() {
 
   // We need to attach the servo to the used pin number
 
   Servo1.attach(servoPin);
 
}

void loop(){ 

   // Make servo go to 0 degrees 

   Servo1.write(0); 

   delay(1000); 

   // Make servo go to 90 degrees 

   Servo1.write(90); 

   delay(1000); 

   // Make servo go to 180 degrees 

   Servo1.write(180); 

   delay(1000); 

}
