
### Locomotion system
![locomo](https://user-images.githubusercontent.com/46952663/57211970-cb51f380-6fff-11e9-8fee-e87911b352e9.PNG)

### Circuit
![locomotion circuit](https://user-images.githubusercontent.com/46957113/57276362-f8b1a680-70be-11e9-8c39-2f911c43df9a.PNG)

![]([locomotion system fw.docx](https://github.com/P-Division-2018-2019/Team-5/files/3152226/locomotion.system.fw.docx))


# BOM

|SPRINT NO |  NAME OF THE CONSUMBLE |SPECIFICATION AND QUANTITY|
|----------|------------------------|--------------------------|
 |    1     |    L-Clamps(MOTOR)     | 4| 
  |   2    |    Screws and Bolts   |  25mm(10)|
 |3|              Chasis    |           28*17|
 |4|            |  Wheels|               8cm|
 |5|              DC Motor  |            4(30 rpm)|



#PROGRAM OF LOCOMOTION SUBSYSTEM 

 #include<Servo.h>

Servo servo3;

Servo servo4;

int i=0,j=0;

int  CW1=6;

int CCW1=7;

int CW2=8;

int CCW2=9;

int pos=0;

 

void setup() 
{   
pinMode(CW1, OUTPUT);

pinMode(CCW1, OUTPUT);

pinMode(CW2, OUTPUT);

pinMode(CCW2,OUTPUT);

Serial.begin(9600);

  
servo1.attach(2);

servo2.attach(3);
}

void loop(){  
  char data=Serial.read();

  if(data=='a')

  {
  Serial.println("Forward\n");

digitalWrite(CW1,HIGH);

digitalWrite(CCW1,LOW);

digitalWrite(CW2,HIGH);

digitalWrite(CCW2,LOW);

  }
     else if(data=='b')

  {
  Serial.println("Backward\n");

digitalWrite(CW1,LOW);

digitalWrite(CCW1,HIGH);

digitalWrite(CW2,LOW);

digitalWrite(CCW2,HIGH);

  }
 
  else if(data=='d')


  {
Serial.println("Left turn\n");

digitalWrite(CW1,LOW);

digitalWrite(CCW1,LOW);

digitalWrite(CW2,HIGH);

digitalWrite(CCW2,LOW);
  }
   else if(data=='c')

  {
Serial.println("Right turn\n");

digitalWrite(CW1,HIGH);

digitalWrite(CCW1,LOW);

digitalWrite(CW2,LOW);

digitalWrite(CCW2,LOW);

  } 

  else if(data=='e')

  {
Serial.println("Stop\n");

digitalWrite(CW1,LOW);

digitalWrite(CCW1,LOW);

digitalWrite(CW2,LOW);

digitalWrite(CCW2,LOW);

}

   
              