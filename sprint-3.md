# subsystem of digging

### Building phase:-  
for this subsystem we used one servo motor for link and another servo motor for bucket,jumper wires,arduino,metal sheet

### Fabrication plan:-
acrylin sheet is cut in the form of link with (18*4) area and required holes is made to place  the servo motors in required position. Metal sheet is molded into a form of bucket which digs and lifts the mud . L-clamps,nuts and bolts are used to fix the servo motors

### Interaction aspects:-
There is no energy been transmitted between digging and locomotion system.The excavator receives the signals for locomotion so data is transmitted.As there is no material been transmitted,there is no material interaction between locomotion and task planning.There is no interaction between wheels and bucket.

### Testing phase:-
Initially we tested the working of servo motor by making the connections(Black wire to GND of arduino,red wire to 5V of adruino & white wire to pin of arduino) and uploading the program written below


### Program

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

![](https://user-images.githubusercontent.com/46957113/57323027-94283300-7122-11e9-9c42-3f3fad650d43.jpg)