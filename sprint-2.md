subsystem of task planning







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

