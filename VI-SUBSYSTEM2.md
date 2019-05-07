### Task planning 


![2ND](https://user-images.githubusercontent.com/46952663/57311180-c88ef580-7108-11e9-944a-31e98ef0507b.PNG)


### Circuit
![dig](https://user-images.githubusercontent.com/46952663/57277613-20eed480-70c2-11e9-9825-c1833de1d79b.PNG)





# BOM
---------------------------------------------------------------------------------
|SPRINT NO  | NAME OF THE CONSUMABLE |SPECIFICATION AND QUANTITY|
---------------------------------------------------------------------------------
    | 2    |  ACRYLIC SHEET  |           | 
     |       |SERVO MOTOR|            1|
      |     | SCREWS AND BOLTS|       4|
       |   |  male to male wires |     6|


else if(data=='f')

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
  
  
 else if(data=='i')

  {
  for (pos = 0; pos <= 180; pos=pos+1) 
 
   { 
    servo2.write(pos);  
            
    delay(1);    
                   
  }

  }

  
  else if(data=='j')

{
  for (pos = 180; pos >= 0; pos=pos-1)  

    {
      servo2.write(pos); 
             
    delay(1);
                       
  
  }

  }


  else if(data=='k')

  {
  servo2.detach();

}

 } 


