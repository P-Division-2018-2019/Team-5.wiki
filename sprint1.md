# system; locomotion system
## building phase ;for this system we used a chassi,4 dc motors ,2 realays, arduino and jumper wires


## fabrication plan;
## a metallic base of 17*28 cm dimension   was taken and made holes as per requirements,L-clamps and nuts and bolts are used to join each dc motor to wheel .

## interaction aspect;
## there is a special interaction betwen locomotive system link and bucket momen, there is a data  interaction which is controlled by bluetooth model


## testing phase ;
## initially we tested working of each  dc motor whether they work properly or not. The working  of dc motors is controlled by 2 channel relay.for program to enter
##  in  arduino  which controls working of bot.



#PROGRAM OF LOCOMOTION SUBSYSTEM 

 #include<Servo.h>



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

![](https://user-images.githubusercontent.com/46957113/57318989-29bec500-7119-11e9-925f-27128786d829.jpg)

   