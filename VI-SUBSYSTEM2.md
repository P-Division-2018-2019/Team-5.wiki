### Task planning 

![with links](https://user-images.githubusercontent.com/46952663/57212321-f5f07c00-7000-11e9-9705-a2fa625206c7.PNG)

### Circuit
![task planning](https://user-images.githubusercontent.com/46957113/57276452-52b26c00-70bf-11e9-9591-5524bfd78376.PNG)




# BOM
---------------------------------------------------------------------------------
SPRINT NO   NAME OF THE CONSUMABLE SPECIFICATION AND QUANTITY
---------------------------------------------------------------------------------
     2      ACRYLIC SHEET              
            SERVO MOTOR            1
            SCREWS AND BOLTS       4
            male to male wires      6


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


