# subsystem of task planning
# sprint 2 
### building phase; to build this system we used chassi made up of acrylic sheet and servo motor (4-kg-cm torque) 
###  and connecting wires and arduino and bread board .

### fabrication phase; acrylic sheet 17*17 is taken and made holes on it  .Nuts and bolts are used to connect chassi and metallic servo.

## interaction system;
### there is a special interaction between locomotion and digging and also link movement .there is a data interaction where chassi movement clockwise and anticlockwise controlled by bluetooth model.

## testing phase;

### initially  we tested working of servo motor whether it is 180 or 360 degree servo throught arduino and finally connected it to chassi








### Program
#include<servo.h>

void setup()

{

servo.attach(2);

}

void loop()

{ 
 if(data=='f')


 {
for (pos = 100; pos >= 0; pos=pos-1) 
{
      servo1.write(pos);
   
      delay(1);  

  } 
}

  
  else if(data=='g')

{
    for (pos = 0; pos <= 100; pos=pos+1)
  
   { 
    servo1.write(pos); 
             
    delay(1);   
                    
  }
  
  }
  
  else if(data=='h')

  {
  servo1.detach();

}  
  
  
 }

![](https://user-images.githubusercontent.com/46957113/57322063-4f9b9800-7120-11e9-9814-3ecd759e2933.jpg)