# subsystem of digging

### Building phase:-  
for this subsystem we used one servo motor for link and another servo motor for bucket,jumper wires,arduino,metal sheet

### Fabrication plan:-
acrylin sheet is cut in the form of link with (18*4) area and required holes is made to place  the servo motors in required position. Metal sheet is molded into a form of bucket which digs and lifts the mud . L-clamps,nuts and bolts are used to fix the servo motors

### Interaction aspects:-
There is data interaction between task planning and digging ,locomotion

Testing phase:-Initially we tested the working of servo motor by making the connections and uploading the program written below





Program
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

