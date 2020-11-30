# THE IDEA
The aim of our project is to keep students and teachers safe in their classrooms by enforcing the class limit for students, letting the teacher know if there are too many people in the classroom via LED display or audible buzzer alert.

## How We Intend To Do It
We plan on executing this project idea using two sensors at the door of choice that will count when a student enters and when a student leaves (e.g. If Sensor1 is passed and then Sensor2 is passed, add 1 Student. If Sensor2 is passed and then Sensor1 is passed, take away 1 Student.)


## Sprint/Cycle 1: LDR
### Discover
We looked up how to set up a laser tripwire to use for our project at each door and we think we know well enough how to set it up from the tutorials we read. We plan to use a laser and an LDR to test for when the laser has been tripped

### Design
For now we're just going to create a rough version using the breadboard as a mount to test if we can go ahead with using a tripwire as the main sensor for our project, we need to check if the laser pointer we have is strong enough and check if the LDR will sense the laser consistently enough to be predictable

![](https://camo.githubusercontent.com/da567a241feab4f4adc6e13a1152d58e2be75c363681741ffe680f5229ba258d/68747470733a2f2f312e62702e626c6f6773706f742e636f6d2f2d413757766b5f4461566c6b2f576c3345735565566b77492f41414141414141412d6e382f5f33646a36422d445870413437716c55554750335752452d67787a4b3335444941434c63424741732f73313630302f6c64725f73656e736f725f62757a7a65725f62622e6a7067)

### Develop
We set everything up pretty easily, just plugging everything into the breadboard for a quick test before moving forward

### Test
The test went horribly, the LDR wasn't sensitive enough and the laser was barely visible because the Raspberry Pi couldn't provide enough power to it, we thought about buying a more powerful laser to use for our tripwire but decided against it, we also realised that to make this project we would need to set up two Raspberry Pis and two LDRs/Laser pointers. We thought this would be too many variables to ensure a predictable and accurate system so moved on to our next cycle


## Sprint/Cycle 2: Ultra Sonic Sensor
### Discover
We had a look for some other options to use for our sensors and during a class where we learnt to set up Ultrasonic Sensors we realised that they might actually work for our project, they would be more accurate than a laser tripwire and would also only require one Raspberry Pi to set up

### Design
We plan to use a similar method of set up to the first cycle by creating a rough version with a breadboard to check if Ultrasonic sensors will work for our project and check whether they are accurate enough to count students predictably 

![](https://github.com/STJRush/toast/blob/master/images/IMG_3540.PNG)

### Develop
Setting up. the Ultrasonic sensors took a little bit to do but once done they were very accurate and we had hope they would work well for our project. We used Rovers that we found in the cupboard of the computer room as mounts for the Ultrasonic Sensors so we could establish a working code that will count the number of students crossing the sensors, or in this case our fingers. On the opposite side we set up cardboard boxes to give the Ultrasonic Sensors a default distance to expect (e.g. We can say if the distance is less than 10 which is where the cardboard box is there is probably somebody or something passing the sensors)

### Test
During the testing of our project we struggled temporarily to get sensor 2 to display its reading as well as reading both sensors simultaneously however we realised this was an issue within the code and resolved it, from there we just tried to get the student counter to count accurately.

## Functional Test
We executed a functional test on our project and succeeded, the ultrasonic sensor reads accurately when someone enters/exits the door of the computer room. We had trouble adjusting the distances for each sensor at first but fine-tuned it to a point of reasonable accuracy, we're very happy with this result and will move forward to create a more refined version

![](https://github.com/STJRush/toast/blob/master/images/IMG_3564.JPG)

## Potential Problems
- People standing in the doorway, causing an up count that is not accurate
- Class ending earlier than usual, disrupting the date/time reset we plan to implement for the start of each class
- Groups of people walking in at the same time will harm the accuracy of the system
- There is a margin for error quite large with the sensors due to them being on the floor, we plan to mount the sensors higher in the future
- The door might get in the way/knock something over when closed, a mounting bracket should solve this

## Sprint/Cycle 3: Condensing project in size
### Discover
To allow the system to fit nicely into the doorway of the computer room we must ensure that it is smaller in size and more compact, we will create a more permanent set-up which should achieve this compactness. We would also like to add a microbit so there is a more visual way to read how many students are in the classroom

### Design
For now we will use rovers as mounting mechanisms for the ultrasonic sensors. At the moment these are not screwed in so we will do that now. We will mount our breadboard to a more permanent platform to keep all the jumper cables connected securely. This will improve the overall function of the system also as it will decrease our margin for error

### Develop
We started with trying to connect the microbit to use as a display. We started by trying to figure out a way to connect it through the GPIO of our raspberry pi however this proved to be quite difficult and so we then tried connecting using bluetooth, there was alot of devices discoverd by the Raspberry Pi and we struggled to find which was the right one

![](https://github.com/STJRush/toast/blob/master/images/IMG_3574.JPG)


### Test
We'll be doing our test soon, just need to get the microbit working as a display first


