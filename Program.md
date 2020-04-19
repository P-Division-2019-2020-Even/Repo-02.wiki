
// Include the Servo library 
#include <Servo.h> 
// Declare the Servo pin 
int servoPin1 = 3;
int servoPin2 = 5; 
int servoPin3 = 6;
int servoPin4 =9;
int servoPin5 =10;
int servoPin6 =12;
int servoPinB=13;

// Create a servo object 
Servo Servo1,Servo2,Servo3,Servo4,Servo5,Servo6,ServoB;
void setup() {
  // put your setup code here, to run once:

  ServoB.attach(13); //blow hole
  Servo1.attach(3); //1st hole
   Servo2.attach(5); // 2nd hole
   Servo3.attach(6); //3rd hole
   Servo4.attach(9); //4th hole
   Servo5.attach(10); //5th hole
   Servo6.attach(11); // 6th hole
  
    }
    //note_functions of A B G E F# E' C' G' F#' D D'
void A_note()
{ 
  ServoB.write(0);
 Servo1.write(90);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
  }

   
void B_note()
{  
  ServoB.write(0);
    Servo1.write(90);
   Servo2.write(0);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
  }  
 void G_note()
 {ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
  }

void E_note()
{ ServoB.write(0);
 Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(0);
   delay(200);
}
void F_hash_note() //F# note
{
   ServoB.write(0);
   Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(90);
   Servo6.write(90);
   delay(200);
}
void E_dash_note() //E' note
  { ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(0);
   delay(200);
  }
  void  C_dash_note() // C' note
  { ServoB.write(0);
    Servo1.write(0);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
  }
   void G_dash_note() //G' note
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
   }

   void  F_hash_dash_note() //F#' note
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(90);
   Servo6.write(0);
   delay(200);
   }
   void D_note()
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(90);
   delay(200);
   }
 void D_dash_note() //D' note
 {
   ServoB.write(0);
   Servo1.write(0);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   delay(200);
  }


  void loop()
  {
    //DDEDGF#
    //D
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();

    //PAUSE
  ServoB.write(0);
  delay(500);


    //DDEDAG
    //D
    D_note();
    
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //A 
     A_note();
    //G
     G_note();

    //PAUSE
  ServoB.write(0);
  delay(500);


    //DDD'BGF#E
    //D
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //D'
     C_dash_note();
    //B
    B_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();
    //E
     E_note();
    //PAUSE
  ServoB.write(0);
  delay(500);

    //C'C'BGAG
    //C'
    C_dash_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //C'
    C_dash_note();
    //B
    B_note();
    //G
     G_note();
    //A
     A_note();
    //G
     G_note();
    //PAUSE
  ServoB.write(0);
  delay(500);

    
  }