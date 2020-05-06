# Auto Hand
# Description:
I chose to construct a robotic hand using household items given our current circumstances. This is important during the COVID 19 pandemic because it could take the place of human contact on doorknobs or other possibly contaminated materials. The initial plan was to utilize the swivel function of the Arduino code and many 3D-printed “tubes” to feed the strings through serving as the joints and "tendons" of the hand. Due to the absence of a 3D printer and sufficient pieces to implement the Arduino physically, I was only able to physically build the robotic hand.


***


# View all of this project's images, videos, and assets [here](https://drive.google.com/drive/folders/1nQ3TCfQbolEjdpBagoa-QRfRgFqb6m7n?usp=sharing)

# The Build:
First, using a knife and scissors, I created the hand by cutting out a tracing of my own hand from cardboard.

Second, using the tubing of mechanical pencils, I fashioned joints of the hand by pasting them to the cardboard using double-sided tape meant to hang things on the wall.

Third, using string, I strung together all of the joints to serve as the tendons of the hand holding everything together and in sync.

Fourth, using more tape and the servo motor, I fastened the servo motor to the wrist of the hand. 

Fifth, I tied each string (tendon) to the blade of the servo motor so that when it rotates the fingers contract to mimic the grabbing motion. 

Had I had a working Arduino with the desired 3D printed pieces, I would have had a more functional hand with a little bit more autonomy and flexibility without the fear of fastenings coming loose.

# Code (Inputs/Outputs):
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