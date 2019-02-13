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

[black_box.docx](https://github.com/P-Division-2018-2019/Team-5/files/2859160/black_box.docx)



## BLACK BOX
|Input                            |         Processing             |      Output              |
|---------------------------------|--------------------------------|--------------------------|                         
|Electricity                      |                                |    Digging               |                                             |Signal                           |           SYSTEM               |     Lifting              |
|Sand                             |                                |    Locomotion            |
| Signals                         |                                | Displacing the material  |
                           

### Functions

|serial no.|Functions|
|----------|---------|
|1| Motion of the bot in both rotational and transitional(Right,Left,Forward,Backward).|
|2|Digging of Land by arm movement.|
|3| Scooping of the material.|
|4| Transporting.|
|5|Loading the container.|
|6|Buzzer.|
  
[box.docx](https://github.com/P-Division-2018-2019/Team-5/files/2859177/box.docx)
[box.docx](https://github.com/P-Division-2018-2019/Team-5/files/2859177/box.docx)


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



[morphological tree review 3.docx](https://github.com/P-Division-2018-2019/Team-5/files/2855989/morphological.tree.review.3.docx)


## Morphological chart

|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|---------|------|------|------|------|
Locomotion|crawler|stud Tyre|rail|spike Tyre|
Digging   |front rotater buckets|side rotater buckets|single bucket|tubs|
Buzzer    |Light|Sound|Vibrate|Display|
Movements  Rotationaland Transistional Rotational Transistional


Concept 1

![](http://www.botmag.com/wp-content/uploads/2015/05/IMG_3296.jpg)

Concept 2

![](https://i.ytimg.com/vi/sX0TLCB8mkg/maxresdefault.jpg)

Concept 3

![](https://images.prod.meredith.com/product/169968fc37731f83fc135956bf6d2d0f/1506553292305/l/excavator-style-vehicle-car-toys-kids-transforming-robot-transformation-toys-anime-action-figure-class-toy-great-gifts)
Concept 4

![](https://blogs.solidworks.com/teacher/wp-content/uploads/sites/3/6a00d83451706569e201538f0a4557970b.jpg)






