### Get 24/7 Support On Gitter
[![Gitter](https://badges.gitter.im/C-R-A-K-E-N/C.R.A.K.E.N-Support.svg)](https://gitter.im/C-R-A-K-E-N/C.R.A.K.E.N-Support?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

# C.R.A.K.E.N (Character Recognition And Knowledge English Narrative) 
C.R.A.K.E.N is an OCR (Optical Character Recognition) device to assist people with education, independent reading, and daily needs if they are suffering from Dyslexia or Dyspraxia. Through the use of OCR with 'PyTesseract', the program is able to parse text from a page using a camera and break it up into syllables for a user that may be troubled with reading to read a text from a page or web page much easier.

<p align="center">
  <img src="https://github.com/STJRush/toast/blob/master/images/kraken.png" alt="drawing" width="100" />

</p>
C.R.A.K.E.N is effective and useful to students because if a student has dyslexia sometimes they can have difficulty reading, including reading aloud, problems spelling, mispronounce names or words or they can have problems retrieving words, Difficulty seeing (and occasionally hearing) similarities and differences in letters and words. C.R.A.K.E.N focuses on the struggle of reading and breaks up the words which will enable the student to read easier with fewer mistakes. It should also allow them to relax a little and read smoother.

# Key:
Programming much like rocket science has way too many acronyms to count, like what's a COPV or MVac-1D anyway? So here's a short and helpful key:

**OCR** = Optical Character Recognition

**CV2** = OpenCV (Open Source Computer Vision Library)

**LSTM** = Long Short-Term Memory

**DPI** = Dots Per Inch

# Agile:
**Agile development was much better suited for us for these reasons;**
 1) Agile works for cloud-based integration of the user interface database allowing us to change cloud providers,
 2) Agile development works better for the system integration of hardware giving us the ability to switch hardware mid-project,
 3) Agile gives us an opportunity to work closely with the project in a small team,




# Sprint 1: Virtual Prototyping and Early Development 
![Code](https://raw.githubusercontent.com/STJRush/toast/master/images/2020-11-16-092020_1280x1024_scrot.png)

# Objective: 
The first objective for our first sprint was to create all dependencies needed to run our character recognition and to secondly develop a first early prototype that could crudely read a text regardless of accuracy. This would act as the base model that we would build on. It is, for this reason, we chose to use the “Agile” development style as it allowed us to build on top of older models and improve their accuracy and roll back models where needed in the event of issues.

# Discover:
C.R.A.K.E.N needed to begin with an early proof of concept to show us that a Raspberry Pi meets the necessary requirements to perform OCR operations onboard a Pi. We initially set out by creating a virtual model setup to run character recognition from a local image on board. The need for this was critical as the final program would be pulling the image from the mounted cameras directory and running it in the OCR program. If this part didn't function correctly the OCR program wouldn't be able to locate an image to run and as a result, kill the program.

# Design: 


The Raspberry Pi from the initial load and stress testing holds the capacity to run low-level character optimization on board the Pi without the need for additional cloud-based assistance. The initial design falls on the flexibility of the Pi hardware and what designated ports we need to gain access to. The I/O we will be using will consist of status LED's and possibly an indication speaker or buzzer. Access to the GPIO, DSI, and USB 3 ports are required to maintain the functionality of C.R.A.K.E.N. The design is free of any bulk loads or ugly looking extras needed to maintain its functionality as most dependencies are software-based. A Raspberry Pi and a camera, it's that simple.

![Diagram1](https://raw.githubusercontent.com/STJRush/toast/master/images/crkndg.png)

# Testing (Evaluation)
![code](https://raw.githubusercontent.com/STJRush/toast/master/images/2020-11-19-092418_1280x1024_scrot.png)
### Woah It Worked

Success!!! C.R.A.K.E.N successfully translated text from our appropriately named “pleasework.png” image to a text file locally. The objective of this task was simply to test our program and equipment and then push it to failure...which didn’t take a lot to accomplish. The program ran OCR on three lines of text and then a string of numbers, the text, grammar, and punctuality ran perfectly citing no issues however the string of numbers returned with some skewed results. C.R.A.K.E.N found it difficult to process numbers, this issue however should not be relevant as all we plan on processing is text. 

<p align="center">
  <img src="https://github.com/STJRush/toast/blob/master/images/explain.png" alt="drawing"  />

</p>

### Test Image

Pictured above is the aforementioned test article that we used to run our first processing using OCR and where we got our first set of data from the test. As previously mentioned the device is finding it difficult to identify numbers when grouped together. Although not concerning it may be a good idea to follow up to ensure that this issue does not become deep routed.

# Background:
![flow](https://raw.githubusercontent.com/STJRush/toast/master/images/9E55AE7B-995B-467D-B13F-7C23CBA6F251.png)

OCR is really simple and works on the same basis on AI with the same terminology and training of models. With PyTesseract you are calling a pre-made model to run processing however what you give it and what it outputs is all yours. The above chart demonstrates the process of how C.R.A.K.E.N goes from some text within an image, to the text within a said image within an editable text file. 

# Summary, Takeaways, Data, Code, and Next Steps - Sprint 1
### Summary

Sprint 1 ended in a success accomplishing all necessary tests needed to certify that the program has feasible values and can proceed further in development and testing. Sprint 1's primary target was to achieve a running basic OCR machine and get test data from this to advance our device. The test produced a .txt file with the translated sentences in under 1 second allowing us to draw from Sprint 1 as a success and to prepare for Sprint 2.

### Takeaways

The most important takeaways being that the OCR program runs at a fixed resolution and to run optimally needs to be given the images DPI when running. This much like the issue with our numerical data is not a critical issue as the program is still able to healthily run processing and produce an accurate text file to the image input. Another takeaway is that the final executable program needs to provide the program with the image's full path in order for the OCR program to find it.

### Data

The tests data gathered gave us a processing time and DPI resolution returned from the test:

**Time** = 0.42 Seconds

**Resolution DPI After** = 304 (Estimated by Tesseract)

The test shows us the biggest factor of the DPI in the amount of white space being detected per inch compared to text ratio. The DPI is calculated by many dots can be placed within 1 inch of line space. Over 300 DPI gives us a good representation that C.R.A.K.E.N is performing healthily and isn’t hindered in any way in regards to processing layers.
### Code

The code running to produce this data can and all of the above can be replicated by performing the following tasks in a Linux based environment, works for VM's and local devices running an up to date version of Pip;

`$ sudo apt-get install tesseract-ocr -y`

`$ tesseract --version`

`$ pip install pytesseract`

The above code provides you with the commands to download, install, and check your version of Tesseract. The below code when ran with a full image path and a legible text will read it, and perform optimization transferring its findings into a 'text_result.txt' file in your Pi's home folder.

`$ tesseract imagespath.jpg text_result.txt`

### Next Steps

C.R.A.K.E.N is now ready to advance to Sprint 2 and take with it the progress developed from Sprint 1. In Sprint 2 we will focus primarily on increasing the accuracy of our current model and researching and developing ways in which to integrate our code into the full platform. In Sprint 2 C.R.A.K.E.N will be thrown much more difficult challenges such as trying to read handwritten notes of different caliber in legibility to analyze accuracy in handwriting. 

# Sprint 2: Accuracy Improvements and Bigger Challenges

# Objectives:

The new set of objectives that we have planned for Sprint 2 are aimed to create a high-functioning testbed model for our program to run on. We aim to achieve a higher level of accuracy in processing and in order to achieve this we will need to give C.R.A.K.E.N more detail about the image that it is receiving such as its DPI, the language its processing, its original format. This data is easily found within the image file and can be brought over as a variable for processing. In this next stage, we also aim to test C.R.A.K.E.N in much more strenuous ways by giving it handwritten documents and obscured text. We want to be able to gauge C.R.A.K.E.N's breaking point and to what moment in processing it will cease to understand what it is given.

# Discover:

In Sprint 1 we discovered that although functional the program ran into numerous issues when attempting to recognize strings of numbers and small grammatical issues. The tests being run in Sprint 2 will primarily focus on improvement in accuracy on the critical issues. The discovered issues for processing show us that text being processed needs to be reasonably spaced apart to ensure the OCR does not pick up a single character as a multiple (more in "Testing & Evaluation"). 

# Design: 

The new more thorough tests were designed with accuracy in mind, (Yes finally enough waffling on, time for data). The first test checked a paragraph against C.R.A.K.E.N and compared the accuracy of a full text against our original test text in Sprint 1. The reason for this test is to simulate a paragraph in a book and how accurate the results translated into the .txt file would be. This test was obviously critical as it would demonstrate C.R.A.K.E.N's accuracy when reading pages of a book. The second test was the testing of handwriting and how C.R.A.K.E.N would respond to handwritten text. This test was exciting to see as its success would provide proof of concept that we can translate handwritten text into a digital format to turn this text into syllables. This test would allow us to provide another medium in which the software is able to assist the user in handwritten texts as well as printed text on paper.

# Testing (Evaluation)
### Summary
Well....at least some things work. We threw everything including the kitchen sink at C.R.A.K.E.N and the performance was on par with what he had expected. Despite some minor issues regarding grammar in some of the paragraph tests we seen no massive issues. 

### Paragraph Test

The paragraph test was our first long format test. Written with large and spaced out font we had high expectations for the performance of C.R.A.K.E.N processing system. 

![Paragraph](https://raw.githubusercontent.com/STJRush/toast/master/images/testocr.png)

### HandWritten Test

![Handwritten](https://raw.githubusercontent.com/STJRush/toast/master/images/handwritten.png)

![HandActual](https://raw.githubusercontent.com/STJRush/toast/master/images/handwrittenactual.png)

### Long Reference Paragraph Test

**Poem Reference**

![LongPara](https://raw.githubusercontent.com/STJRush/toast/master/images/lakestuff.jpg)

**Poem Translated By C.R.A.K.E.N**

![lioif](https://raw.githubusercontent.com/STJRush/toast/master/images/poem1.0.png)

### GD Library Bug

We finally figured out the reason as to why the spacing was so messed up!! Only problem is that it’d an issue with Google Tesseracts internal use of the GD Graphics Library software for server side processing. 

# Sprint 3: Syllable Installation and Preliminary Test 

# Discover:

The primary focus of Sprint 3 is to create and implement our syllable segmentation program into a text file test

# Design:

# Testing:

# Sprint 4: Firebase App Setup 

# Discover:



# Design:

# Testing: