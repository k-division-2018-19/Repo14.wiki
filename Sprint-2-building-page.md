# Sub system name 
## Game process
###  Virtual implementation

![56610605-7391b080-662d-11e9-9d81-6ecf0985f422](https://user-images.githubusercontent.com/47117903/56763823-e4b59d00-67c0-11e9-8d2e-1bc0f0021bc1.png)

# INTERACTION

•	When is ball is enters inside it interacts with game process unit.

•	When the ball is put inside the hole, it also  interacts with score computing unit.

# Fabrication plan

Sprint 2 included fabrication of the plates controlling the ball. These plates were designed as per required demensions  in CAD.Then through lazer cutting plate supporter and hole required was formed. Plate were made by foam sheet. The acrylic piece was then attached to a foam of 4 mm thickness which acts as the main controller of the subsymtem. Servo  Motor is fixed to the plates . It rotates clock wise through app control.The ball has to dribble on the plates.

# Program


#include <Servo.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;

const int ir=7,right=9,left=33,mright=45,mleft=51;

int b=0,R,L;

Servo myservo,myservo1;

int pos = 0,pos1=45; 

void setup() 

{

  // put your setup code here, to run once:

  Serial.begin(9600);

  pinMode(right,INPUT);

  pinMode(left,INPUT);

  pinMode(ir,INPUT);

  myservo.attach(mright);

  myservo1.attach(mleft);

 }

void loop() 

{

  // put your main code here, to run repeatedly:

  int ch=0;

  R=digitalRead(right);

  L=digitalRead(left);

  if(R==LOW)

        ch=1;

  if(L==LOW)

        ch=2;

  switch(ch)

  {

    case 1:

    Serial.println("Right");

    for (pos = 0; pos <= 45; pos += 1)

        { // goes from 0 degrees to 45 degrees

        // in steps of 1 degree

        myservo.write(pos);              // tell servo to go to position in variable 'pos'

        delay(5);                       // waits 15ms for the servo to reach the position

        }
        for (pos = 45; pos >= 0; pos -= 1 ) 

        { // goes from 45 degrees to 0 degrees

        myservo.write(pos);              // tell servo to go to position in variable 'pos'

        delay(5);                       // waits 15ms for the servo to reach the position

        }

     break;

     case 2:

     Serial.println("Left");

     for (pos1 = 45; pos1 >= 0; pos1 -= 1 ) 

        { // goes from 45 degrees to 0 degrees

        myservo1.write(pos1);              // tell servo to go to position in variable 'pos'

        delay(5);                       // waits 15ms for the servo to reach the position

        }

        for (pos1 = 0; pos1 <= 45; pos1 += 1)

        { // goes from 0 degrees to 45 degrees

          // in steps of 1 degree

         myservo1.write(pos1);              // tell servo to go to position in variable 'pos'

         delay(5);                       // waits 15ms for the servo to reach the position
        }

        break;
  }
  digitalWrite(right,HIGH);

  digitalWrite(left,HIGH);
}
