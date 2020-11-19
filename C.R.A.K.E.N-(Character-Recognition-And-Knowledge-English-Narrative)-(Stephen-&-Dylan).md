# C.R.A.K.E.N (Character Recognition And Knowledge English Narrative) 
C.R.A.K.E.N is an OCR (Optical Character Recognition) device to assist users with their education, independent reading and genuine daily needs of the user who has dyslexia. Through the use of OCR with 'PyTesseract' the program is able to parse text from a page using a camera and break it up into syllables for a user that may be troubled with reading to read a text from a page or web page much easier.

# Agile:
**Agile development was much better suited for us for these reasons;**
 1) Agile works for cloud based integration of the user interface database allowing us to change cloud providers,
 2) Agile development works better for the system integration of hardware giving us the ability to switch hardware mid project,
 3) Agile gives us an opportunity to work closer with the project in a small team,




# Sprint 1: Virtual Prototyping and Early Development 
![Code](https://raw.githubusercontent.com/STJRush/toast/master/images/2020-11-16-092020_1280x1024_scrot.png)

## Objective: 
The first objective for our first sprint was to create all dependencies needed to run our character recognition and to secondly develop a first early prototype that could crudely read a text regardless of accuracy. This would act as our base model that we would build on. It is for this reason we chose to use the “Agile” development style as it allowed us to build on top of older models and improve their accuracy and roll back models where needed in the event of issues.

# Discover:
C.R.A.K.E.N needed to begin with an early proof of concept to show us that a Raspberry Pi meets the necessary requirements to perform OCR operations on board. We initially set out by creating a virtual prototype and

# Design: 
The design had to be quite small and easy enough to use so it is accessible to a range of different people. The design also required a camera as it was needed to scan the text to be able to break it down while all this needed to be connected to a PI.

![Diagram1](https://raw.githubusercontent.com/STJRush/toast/master/images/coolpic2.0.png)

# Testing (Evaluation)
![code](https://raw.githubusercontent.com/STJRush/toast/master/images/2020-11-19-092418_1280x1024_scrot.png)

Success!!! C.R.A.K.E.N successfully translated text from our appropriately named “pleasework.png” image to a text file locally. The objective of this task was simply to test our program and equipment and then push it to failure...which didn’t take a lot to accomplish. The program ran OCR on three lines of text and then a string of numbers, the text, grammar and punctual ran perfectly citing no issues however the string of numbers returned with some skewed results. C.R.A.K.E.N found it difficult to process numbers, this issue however should not be relevant as all we plan on processing is text. 



# Background:
![flow](https://raw.githubusercontent.com/STJRush/toast/master/images/9E55AE7B-995B-467D-B13F-7C23CBA6F251.png)

OCR is really simple and works on the same basis on AI with the same terminology and training of models. With PyTesseract you are calling a pre-made model to run processing however what you give it and what it outputs is all yours. The above chart demonstrates the process of how C.R.A.K.E.N goes from some text within an image, to the text within said image within an editable text file. 


https://github.com/STJRush/toast/blob/master/images/9E55AE7B-995B-467D-B13F-7C23CBA6F251.png



# Sprint 2: Accuracy Improvements and Bigger Challenges



# Discover:



# Design: 



# Testing (Evaluation)