## Problem Definition 
### Design an excavation bot for the purpose of digging,which is portable,user friendly with higher rate of digging and longer life of battery.Cost of construction should not exceed 3000/-.Total weight should not exceed 1.5 Kg and lift a weight of 500 g. spikes should not exceed 1 cm in length.It should dig a depth of at most 15 cm.It should contain only 4 wheels.The machine should be accessed by wi-fi or antenna and notify users after working .It must have a battery life around 2 hrs .It should stand by itself.

Principle of Excavator
![](https://upload.wikimedia.org/wikipedia/commons/1/1d/Excavator_mechanism.gif)

|Input|Output|
|-----|------|
|Electricity   | Digging  |
|Sand          |Lifting   |
|Signals       |Locomotion|
|              |Displacing the material|




## BLACK BOX

![bl](https://user-images.githubusercontent.com/46957113/52700448-e7646c80-2f9d-11e9-9fac-42f79a13b9e9.PNG)


### Functions

|serial no.|Functions|
|----------|---------|
|1| Motion of the bot in both rotational and transitional(Right,Left,Forward,Backward).|
|2|Digging of Land by arm movement.|
|3| Scooping of the material.|
|4| Transporting.|
|5|Loading the container.|
|6|Buzzer.|
  

![gs](https://user-images.githubusercontent.com/46957113/52700850-e41db080-2f9e-11e9-8176-7a23e1984b68.PNG)



## Sub-Functions

### 1. Motion of the bot in both rotational and transitional.

i. Receiving the signal

ii. Scanning the signal.

### 2. Digging

i.   Locating the position to dig.
   
ii.  Bend to reach that position.

iii. Loosen the material with teeth.

iv.  Start digging.

### 3. Scooping the material

i.  After digging it should collect material.

ii. Lift the collected materials.


### 4. Transporting

i.   After lifting it should move to the target.

ii.  Detect and sense the position of container.

### 5. Loading the container

i. Place the material in the container by lowering its arm.

### 6. Buzzer

i.It senses the completion of work.

ii. After completion notifies us.





![morpho](https://user-images.githubusercontent.com/46952663/52703732-0a464f00-2fa5-11e9-8efc-51a415f25b33.PNG)






## Morphological chart

|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|---------|------|------|------|------|
Locomotion|crawler|stud Tyre|rubber tyre|spike Tyre|
Digging   |front rotater buckets|side rotater buckets|single bucket|tubs|
Buzzer    |Light|Sound|Vibrate|Display|
Movements | Rotational and Transistional| Rotational |Transistional|


Concept 1 ![img-20190213-wa0009](https://user-images.githubusercontent.com/46957113/52703223-ddde0300-2fa3-11e9-8014-da46a0b83317.jpg)
![20190213_152024](https://user-images.githubusercontent.com/46957113/52704084-cbfd5f80-2fa5-11e9-8b85-7825b8d657c9.jpg)





Concept 2  ![img-20190213-wa0005](https://user-images.githubusercontent.com/46957113/52702344-f3eac400-2fa1-11e9-85f3-0aa202fdadff.jpg)



Concept 3 ![img-20190213-wa0007](https://user-images.githubusercontent.com/46957113/52702576-74112980-2fa2-11e9-9477-94a215bf0228.jpg)



Concept 4  ![img-20190213-wa0006](https://user-images.githubusercontent.com/46957113/52702476-3f04d700-2fa2-11e9-9d35-b8cb69597eb0.jpg)







