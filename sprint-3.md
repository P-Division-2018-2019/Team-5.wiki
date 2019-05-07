# subsystem of digging
#include<servo.h>

void setup()

{

servo.attach(3);

}

void loop()

{ 
 if(data=='i')


 {
for (pos = 100; pos >= 0; pos=pos-1) 
{
      servo1.write(pos);
   
      delay(1);  

  } 
}

  
  else if(data=='j')

{
    for (pos = 0; pos <= 100; pos=pos+1)
  
   { 
    servo1.write(pos); 
             
    delay(1);   
                    
  }
  
  }
  
  else if(data=='k')

  {
  servo1.detach();

}  
  }

