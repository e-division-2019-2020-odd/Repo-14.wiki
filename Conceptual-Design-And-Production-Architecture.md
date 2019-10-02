### Prioritized Objectives : 
1. User Friendly 
2. Maintenance free
3. Inexpensive 
4. Safety 

### Assign Weight-age for the Stated Objectives : 
|Sl.No|Objectives|Weight-age|
|---|---|--|
|1.|User friendly| 9|
|2.|Maintenance free| 8|
|3.|Inexpensive| 7|
|4.|Safety| 6|

### PUGH Chart : 
|Objectives|Design idea 1|Design idea 2|Design idea 3|Design idea 4|Design idea 5|
|---|---|---|---|---|---|
|User friendly|+|Datum|+|--|-|
|Maintenance|--|Datum|-|+|++|
|Inexpensive|--|Datum|+|-|0|
|Safety|++|Datum|++|0|-|
|+Score|+15|0|+28|+08|+16|
|-Score|-30|0|-08|-25|-15|
|Total|-15|0|+20|-17|+01|

The best concept selected is DESIGN IDEA 3

### Justifications : 
|Design Idea No.|Objective|Score Given|Justification|
|---|---|---|---|
|1.|User friendly|9|Handling is very tough.|
||Maintenance|-16|It is made up of metallic sheets. It cannot be joined easily if in case we detach the parts.|
||Inexpensive|-14|Metallic sheets cost is very high.|
||Safety|6|The parts are installed in the body so that the parts are safe and wont get damaged and harm anyone.|
|2.|User friendly||Datum.|
||Maintenance||Datum.|
||Inexpensive||Datum.|
||Safety||Datum.|
|3.|User friendly|9|Maintenance is free.|
||Maintenance|-8|Display units cannot be dismantled  easily.|
||Inexpensive|7|Foam sheets are used so it is inexpensive.|
||Safety|12|It is made up of foam sheets, so the parts will not be detached.|
|4.|User friendly|-18|It is not easy to use by the users.|
||Maintenance|8|The battery is fixed outside the body, we can remove it easily.| 
||Inexpensive|-7|Equipment's used are costly.|
||Safety|0|Same as our datum.|
|5.|User friendly|-9|Mechanism is complicated to understand.|
||Maintenance|16|Easy to install and remove the parts.|
||Inexpensive|0|Same as our datum.|
||Safety|-6|The connections will be damaged, if any part gets displaced.|

### Selected design
![](https://github.com/e-division-2019-2020-odd/Repo-14/blob/master/mu%20modle_1(2).jpg)

### Clustering of subsystems
![](https://github.com/e-division-2019-2020-odd/Repo-14/blob/master/IMG-20190929-WA0015.jpg)

### Identified list of Sub-systems : 
1. Head of Bot
2. Body of Bot 
3. Tail part
4. Right fore limb and left hind limb
5. Right hind limb and left fore limb

### Funtion tree VS Component Hierarchy :
![](https://github.com/e-division-2019-2020-odd/Repo-14/blob/master/IMG-20190930-WA0011.jpg)


### System Interaction details table :

||Interaction|S2|S3|S4|S5|
|---|---|---|---|---|---|
||Data|Yes|No|No|No|
|S1|Energy|No|No|No|No|
||Material|No|No|No|No|
||Spatial arrangement|No|Yes|No|No|

In the body part we have sensors, inside eye so data is exchanged between subsystem 2. There is no transfer of energy from subsystem 1. No material is exchanged. There is consumption of space between head part,tail part and body part while movement. 
 
||Interaction|S1|S3|S4|S5|
|---|---|---|---|---|---|
||Data|Yes|Yes|Yes|No|
|S2|Energy|Yes|Yes|Yes|Yes|
||Material|No|No|No|No|
||Spatial arrangement|Yes|Yes|Yes|No|

As there is a battery at basement of body there is power supply to all other subsystems and also data transfer because of Arduino board. No material exchange between subsystems. There is space consumption while moving between subsystems except fifth subsystem.


||Interaction|S1|S2|S4|S5|
|---|---|---|---|---|---|
||Data|No|No|No|No|
|S3|Energy|No|No|No|No|
||Material|No|No|No|No|
||Spatial arrangement|No|Yes|No|No|

No data and material exchange between third and remaining subsystems. No power supply as the battery is present in body part. Only in between body and tail part there is spatial arrangement during  motion.

||Interaction|S1|S2|S3|S5|
|---|---|---|---|---|---|
||Data|No|No|No|No|
|S4|Energy|No|No|No|Yes|
||Material|No|No|No|No|
||Spatial arrangement|No|Yes|No|No|

No exchange of neither data nor material. Spacial arrangement between body part and right fore limb and left hind limb and also  transfer of energy takes place.   

||Interaction|S1|S2|S3|S4|
|---|---|---|---|---|---|
||Data|No|No|No|No|
|S5|Energy|No|No|No|No|
||Material|No|No|No|No|
||Spatial arrangement|No|No|No|Yes|

There is neither exchange of data nor energy nor material and spacial arrangement is involved in subsystem four and five.  

