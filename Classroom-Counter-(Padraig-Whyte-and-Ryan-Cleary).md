# THE IDEA
The aim of our project is to keep students and teachers safe in their classrooms by enforcing the class limit for students, letting the teacher know if there are too many people in the classroom via LED display or audible buzzer alert.

## How We Intend To Do It
We plan on executing this project idea using two sensors at the door of choice that will count when a student enters and when a student leaves (e.g. If Sensor1 is passed and then Sensor2 is passed, add 1 Student. If Sensor2 is passed and then Sensor1 is passed, take away 1 Student.)

## Sprint/Cycle 1: LDR
### Discover

###Design

###Develop

###Test

###
Our first setup was with an LDR and a laser. We planned to have two LDRs on one side of the door and then two laser pointers on the other side. We encountered problems early on, such as the LDR not picking up the laser or the laser not being strong enough. We also soon came to the realisation that this whole setup would require two and possibly three Raspberry Pis. This would also lead to us needing to be able to connect the all the Raspberry Pis to each other which would just be even more unnecessary work. We then decided to switch it up.

## Sprint/Cycle 2: Ultra Sonic Sensor
Our next setup is the Ultra Sonic Sensor setup. This setup already looks ten times better than the LDR one. We first learned how to wire an Ultra Sonic Sensor. We then realised that the Ultra Sonic Sensor measured distance. This meant that not only did we not need the Laser Pointers on the other side of the room, but we also wouldn't need the LDR or the multiple Raspberry Pis. So we took out the LDRs, the Buzzers, everything except the Ultra Sonic Sensor. Not only has we freed up tons of space on the Raspberry Pi and Breadboard, we'd also done about five classes of work in about ten minutes. Right now, we are preparing the second Ultra Sonic Sensor and setting up our counter.

#Design
![](https://github.com/STJRush/toast/blob/master/images/IMG_3540.PNG)

