# THE IDEA
The aim of our project is to keep students and teachers safe in their classrooms by enforcing the class limit for students, letting the teacher know if there are too many people in the classroom via LED display or audible buzzer alert.

## How We Intend To Do It
We plan on executing this project idea using two sensors at the door of choice that will count when a student enters and when a student leaves (e.g. If Sensor1 is passed and then Sensor2 is passed, add 1 Student. If Sensor2 is passed and then Sensor1 is passed, take away 1 Student.)

## Sprint/Cycle 1: LDR
### Discover
We looked up how to set up a laser tripwire to use for our project at each door and we think we know well enough how to set it up from the tutorials we read. We plan to use a laser and an LDR to test for when the laser has been tripped

### Design
For now we're just going to create a rough version using the breadboard as a mount to test if we can go ahead with using a tripwire as the main sensor for our project, we need to check if the laser pointer we have is strong enough and check if the LDR will sense the laser consistently enough to be predictable

### Develop
We set everything up pretty easily, just plugging everything into the breadboard for a quick test before moving forward

### Test
The test went horribly, the LDR wasn't sensitive enough and the laser was barely visible because the Raspberry Pi couldn't provide enough power to it, we thought about buying a more powerful laser to use for our tripwire but decided against it, we also realised that to make this project we would need to set up two Raspberry Pis and two LDRs/Laser pointers. We thought this would be too many variables to ensure a predictable and accurate system so moved on to our next cycle


## Sprint/Cycle 2: Ultra Sonic Sensor
Our next setup is the Ultra Sonic Sensor setup. This setup already looks ten times better than the LDR one. We first learned how to wire an Ultra Sonic Sensor. We then realised that the Ultra Sonic Sensor measured distance. This meant that not only did we not need the Laser Pointers on the other side of the room, but we also wouldn't need the LDR or the multiple Raspberry Pis. So we took out the LDRs, the Buzzers, everything except the Ultra Sonic Sensor. Not only has we freed up tons of space on the Raspberry Pi and Breadboard, we'd also done about five classes of work in about ten minutes. Right now, we are preparing the second Ultra Sonic Sensor and setting up our counter.

#Design
![](https://github.com/STJRush/toast/blob/master/images/IMG_3540.PNG)

