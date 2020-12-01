![](https://github.com/STJRush/toast/blob/master/images/handwash.png)

## **How does it work?**

My project will use a motion censor to detect when somebody puts their hands beneath a tap to start washing their hands and will start a timer which will display a timer that shows people how long they should be washing them.

I'm going with an agile design approach. Why am I doing this?

- I am a group of one, so if I have to change directions the responsibility falls on me instead of other people to solve and I won't have to communicate my errors.
- I have multiple different components that need to work cohesively with each other so I may change the hardware I want to use halfway through in order to make the code work better than I had originally thought.
- I may decide to remove certain additional components depending on time constraint, so designing it one feature at a time and then joining them together at the end is more friendly in regards to changing my mind.

# **Sprint/Cycle 1**

## **The initial idea**

At first, my project Idea was the following. I would use an ultrasonic sensor to detect when somebody put their hand underneath a sink to wash their hands. At that point, a display would show a timer counting down from 20 and a green LED would turn on. If the person moved their hands away before the countdown finished, a buzzer would sound and a red LED would turn on. If the person moved their hands back underneath, the timer would resume.

While I do like this idea, the problem mainly arose in regards to time constraints for the project deadline. IT would be very difficult for me to code each of these individual features to work together since I am a group of 1, so I decided upon a more simple version of this to meet deadlines, and then I would be able to add other features after the first revision was done.

## Revision 1

Being able to completely change the direction of the project like this is the main benefit to agile development. My new project idea was the following: One the ultrasonic sensor detected an object within 20 cm of the tap (which would be hands being washed), it would turn on a green LED which would flash every 1 second. The LED would do this 20 times, representing the 20 seconds that the WHO recommend you should wash your hands for. Once these 20 seconds were up, a red LED would turn on and a buzzer would sound for 2 seconds, showing the person that they have washed their hands for the correct amount of time.

While of course this version of my project is more simplified and requires less software development, once this is a working prototype, it will be much easier for me to alter it and make it more advanced since the foundation of the code will already be in place.

## The hardware

In regards to wiring the hardware, usually one person in the group would do this and the other would start researching and writing the software, however since I did not have a partner, I had to make sure that my hardware was fully functioning before beginning the software. 

I used 4 components and breadboard to accomplish my code. The four components were 2 LED’s, a buzzer and, ultrasonic sensor and a **LOT** of male-male wires.