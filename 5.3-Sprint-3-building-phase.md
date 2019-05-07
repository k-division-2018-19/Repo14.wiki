# Sub system name 
## End game 








# Fabrication 

Its done according the measurments taken in virtual model,the total part is covered with the foam board,the last sub system is ending the game by display the code which is fixed on the foam. The game ends soon after the IR sensor detects the ball, score couting is stopped and scored is displayed on the LCD game ends.

# Interaction

The ball after controlling it enters the subsymtem 3 

# Program

#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

long int score=0;

int b=0,R,L;

void setup() 
{

  // put your setup code here, to run once:

  Serial.begin(9600);

 pinMode(ir,INPUT);
 
  lcd.begin(16, 2);

  lcd.print("Score:");
}

void loop() 
{
 
 // put your main code here, to run repeatedly:
 
 int ch=0;

  if(b==0)

  {
    int I=digitalRead(ir);

    if(I)
    {

      score++;

      lcd.setCursor(0, 1);

      lcd.print(score);

    }

   else

     b++;

}

# Buit subsytem photo

