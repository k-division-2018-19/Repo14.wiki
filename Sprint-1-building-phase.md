# Sub system name
## INITIALIZATION 
### Virtual implementation
![56611059-8f498680-662e-11e9-9232-7c8a205c49ef](https://user-images.githubusercontent.com/47117903/56684665-d185cd00-66ed-11e9-831f-50255da22446.png)
# Fabrication plan

The walls of the outer part are covered with cart sheet. Initializing unit is drilled a hole in accordance with the size of the ball ,and the opening for the entering of the ball is controlled by fixing a stepper motor over there hence its controlled by the start button ,stepper motor moves   180 open the hole for the ball to move in then the ball enters then next gaming process.
# Interaction aspect details
For the input of the ball,it interacts with the game process unit.

Thereby also with score calculating unit soon after the start button is pressed.
  
# Program

#include <Servo.h>

Servo myservo; 


int pos = 0;    void setup() {
  myservo.attach(9);  
}
void loop() {
  for (pos = 0; pos <= 180; pos += 1)
    myservo.write(pos);            
    delay(15);              
  }
  for (pos = 180; pos >= 0; pos -= 1) 
    myservo.write(pos);            
    delay(15);                      
  }
}


# Built Sub system photo