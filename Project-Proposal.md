# **Keyboard Guys: Project Proposal**

Updated 17 September 2016 by [@saltzmanj](https://github.com/saltzmanj)

## Team Members
[Avery Lieu (@arlieu)](https://github.com/arlieu)

[Jake Saltzman (@saltzmanj)](https://github.com/saltzmanj)

[Jason Singh (@MrBitSage)](https://github.com/MrBitSage)

## Abstract 

The Keyboard Guys will construct a system that will aid in learning keyboard and piano. This device will consist of two subsystems. The first is an optical music-notation processing system that will identify notes from hand-written and/or printed sheet music. The second is an under-key lighting system that will indicate where on the keyboard a user should play, based on the identified notes. Major challenges will include capturing consistent images and designing sophisticated machine vision and learning algorithms.

## Background

Most people have tried to learn an instrument, but many are frustrated by using the traditional, formal method of reading sheet music and trying to map symbols on the printed page to notes on a physical instrument. However, this approach may be severely lacking. According to a study done by British Journal of Music Education [1], those who know an instrument tend to view notation as “useful but not crucial”. Among those interviewed, “the goal was to be able to play fluently by ear, a crucial skill for the sort of social playing to which they aspired.” This presents a problem, since there is a huge canon of written sheet music in instructional books and compilations of composers and artists which new musicians want to learn. In short, they need a way to utilize sheet music while involving senses other than just their eyes. 

There are a number of products on the market which at face value attempt to bridge the gap between reading and playing music. One of these products, the “Yamaha Education Suite”, consists of a song-bank hard coded on the keyboard [2]. The user selects a song, and the notes alight while a backing track plays. However, any musician can clearly see that this system is solely for marketing purposes. There is no way for users to use their own music or write up exercises, and even the pre-programmed songs are heavily modified from the source material. For example, the EZ-200 model comes programmed with a song called “For Elise”, as opposed to the actual song “Für Elise”. A much better solution is needed. 

Our proposed project attempts to fix some of these issues. We will be using optical character recognition so that users can utilize sheet music they already own or have written. Additionally, we will have multi-color LEDs on each key which can indicate timing and precision.

Lastly, we will be adding feedback so that we can enhance the learning experience for the students. This feedback is very important as it provides the students with a context for their performance [3]. Further, since the feedback will be provided instantly and accurately by a machine both visually and audibly instead of just verbally by a potentially fallible instructor, the timeliness, method of delivery, and credibility of the feedback will provide the students a better opportunity to engage with what they are learning in a deeper way [4].

## Description of Project

The system is a cyber physical note-classification system that indicates notes from the printed page on a small MIDI keyboard. It consists of two major systems, namely note recognition and note indication.

### Note Recognition

The note recognition system will consist of a camera oriented to scan a piece of sheet music. For simplicity, sheet music be written on a special piece of paper with fiducial marks. The camera will capture the page, segment the notes using image processing algorithms, and classify them using a machine-learning algorithm. A simple USB camera will be used to capture the notes on specially printed staff paper with fiducial marks. The marks will help center and align the image, making segmentation and scaling much easier from a programming perspective.

Machine learning algorithms will be heavily featured in this part of the project. Traditionally, music-feature classification has relied on pattern recognition techniques that attempt to match patterns found in the music to a library of standard musical shapes [5]. This requires an a-priori hard-coding of symbols, and all sorts of complicated classification rules. An alternative approach that takes advantage of improved computational ability is using machine learning algorithms. There are two types of problems well-suited for these algorithms, namely clustering and classification. The project objective is a type of classification problem; we want to classify a greyscale image as a certain type of musical note. The algorithm “learns” by “training” on a large set of pre-labeled “feature vectors” (in this case images), and through sophisticated and time-consuming computation learns which “features” (in this case pixels) produce the lowest error in prediction. The end result of this training is a matrix of coefficients which act as weights for each feature. Multiplying the feature vectors by the coefficients produces a probability for each outcome, and the outcome with the highest probability is selected [6].


A family of algorithms called neural networks are well-suited for image recognition. These algorithms attempt to emulate the way brains function through the use of simulated neurons. These neurons are layered as shown in Figure 1. Neurons are connected by axons, represented by arrows. Each axon has a certain weight which represents a contribution of the source neuron to the output of the destination neuron. Through minimization, one can train the neural net to determine axon weights that result in highly accurate predictions. The number of neurons, though, is up to the designer. For a feature vector of size 1600 (say, a 40x40 image), and an output vector of size 2 (say, whole-note or quarter-note), there would be 1600 neurons in the input layer and 2 neurons in the output layer. The choice of the size of the hidden layer or layers is up to the system designer, although in general taller and deeper hidden layers produce better results.

![Figure 1: A simple neural network](https://github.com/saltzmanj/keyboardguys/blob/master/www/image.png)	
_Figure 1: A simple neural network_

Below is a simple diagram of the image processing and machine learning pipeline we envision. Training occurs on a PC using Python and/or MATLAB, producing a vector of coefficients used by the classification algorithm. Images are captured from a USB camera, which is then segmented and vectorized to a standard size by programs on the myRIO. Using the coefficients from training, the image is classified. The result is translated to a location and duration on the keyboard lighting system, which is then transmitted over a serial connection to underkey LCDs. If time allows, feedback from the keys will be piped back to the PC (possibly via the myRIO) so the learning algorithm has more training data. Note that the training section is static, meaning it only needs to be run once. Once the coefficients from training are available, there is no need to re-run the algorithm unless more data is available.

![](https://github.com/saltzmanj/keyboardguys/blob/master/www/mlpipeline.png)
_Figure 2: Machine Learning Pipeline_

### Note Indication

The note indication system will consist of a small MIDI keyboard (44-64) keys with LEDs mounted under each key. A small PCB with an LED driver and tricolor LED will be placed on the underside of the keys. They will be connected using ribbon cables to the myRIO which will control timing and communication with the LED drivers. Since the ribbon cable will be quite long, and interference with the electronics of the keyboard is a major concern, and LED driver with differential signaling will be used. Additionally, we will pipe the output of the shift registers of the LED back into the myRIO to monitor for data corruption. Power will be connected to each key on a +5V rail. Current supply may be an issue depending on the components used; if more current is needed we will add an external power supply to make up for the current limits from the myRIO. 

![](https://github.com/saltzmanj/keyboardguys/blob/master/www/general_pipeline.png)
_Figure 3: Overall System Diagram_

### General Engineering Challenges

A major challenge will be recognizing musical characters on a printed page. This is a research problem that has been worked on for a while, so we will be utilizing prior work heavily. That being said, very good note recognition software has an accuracy of only around 85%; it’s hard to be considered a good musician if you only get 85% of the notes correct. Therefore, we are going to initially limit the input to simple music, say 1 staff of C-major scale quarter notes at 120 bpm in standard position. If this goes well, we will iteratively add more functionality such as staff and key recognition. 

Another challenge we anticipate is gathering enough data to be able to properly train the machine learning algorithm to properly detect the notes. We have considered two potential solutions to this so far. The first would be to find the needed data through the research we will be conducting on note recognition. This will obviously only work if somebody has already taken the time to identify a large number of notes. The second potential solution would be to create an online mini-game that we can ask our fellow students and other people online to play in which we essentially crowdsource the note recognition and use that data to train the algorithm. Studies have shown this as a very promising technique; for a small investment in time and prizes, accuracies for speech transcription (which machines perform relatively poorly at) are well under 10% [7]. Our task is simpler than speech transcription, so it would be reasonable that we could achieve even better accuracies.

The hardware setup will produce a number of interesting challenges. Firstly, we will be retrofitting an existing product (an electronic keyboard) with new functionalities. Dimensions of PCBs, wiring length, and power configuration will depend heavily on the physical properties of the keyboard. Extensive time will need to spent finding and measuring where we can attach components on the keyboard. There is also the possibility of tapping into the keyboard’s power supplies. The myRIO datasheet [8] indicates a maximum of 100mA and 150mA of current on each of the +5V and +3.3V connectors, respectively. Depending on component, this may not be enough. Using the keyboard’s power might allow us to cut down on additional parts and power supplies. It will also, in our opinion, make the system more elegant and potentially marketable. 

## Deliverables

We will build the note recognition and note indication portions of our projects separately. Note recognition is strictly software and will involve writing machine vision algorithms, machine learning algorithms, and coordinated timing functions. The machine vision algorithms will convert the matrices that compose the images taken from our camera into meaningful values to be used by the machine learning algorithms. The machine learning algorithms will process hundreds of image examples and store data for pattern recognition. Finally, the timing functions will direct the hardware components of our system. One thing that will be important to keep in mind is the hardware limitations of the myRIO. We are certain the image processing would fly through a quad-core workstation with 16 GB of memory and dedicated graphics card. However, these luxuries are note available on the myRIO. Care will be taken with regards to task scheduling and computation time so that things progress (and crash) smoothly. Luckily, LabVIEW VIs provide some of this functionality, as indicated in NI’s documentation [9]. 

Note indication is our hardware portion of this project. It will involve building a customized keyboard, power sources, PCB boards, and a cable system. The keyboard will need to be customized in order to handle lighting for indicating correct key sequences and timing. The PCB boards will receive directions from the program and direct the lighting accordingly. Because we will be using multiple boards to handle key lighting, we will also need multiple power source catered toward the boards. Lastly, a cable system will need to handle the connections between LEDs in keys and PCB boards and power sources.

## Timeline and Responsibilities

There are several key components in our project that need to work in concert to deliver the experience we are aiming for. Luckily, these components can be built and tested independently of one another. We have taken these sub-systems and divided them up amongst the three of us. 

Jake will be handling the PCBs, including how to power them and how they will communicate with the myRIO. He will start off by researching, acquiring, and testing possible different components for the PCBs on a bread board. Once he has finalized the components, he will need to design the PCBs that will hold the components and must fit into the keyboard we use. This process will have to be an iterative one that slowly increases in how many components we manufacture at once since we don’t want to have scrap upwards of 80 small PCBs each iteration. Jason will be working with Jake to configure how the microcontroller will interface with the LEDs on the PCBs.

Jason will also be implementing the note capturing / machine vision system. He will need to start by formalizing what inputs the system will be expecting. He will need to consider where to place fiduciary marks, how much of a page will be imaged at once, how to place guides on the paper for the user that don’t interfere with note recognition down the line. Once these parameters are formalized, he will need to research, acquire, and test cameras to determine which one delivers the best representation of the flat pages we will be working with. Once the input parameters have been formalized and a camera selected, he will then implement the actual machine vision using the myRIO’s existing imaging libraries. As he finishes up these tasks, he will start working with Avery to get the note recognition as efficient as possible by leveraging the FPGA chip in the myRIO.

Meanwhile, Avery will be working on implementing said note recognition. He will need to work on this in a very iterative manner with each iteration requiring him to either implement or improve a machine learning algorithm, train the algorithm, and then test its efficacy. He will need to work out a solution to one of our main problems during this time: where to get enough data to train the algorithm. Once he has solved that problem and gotten an algorithm that can detect a basic C-major scale at 120 bpm, he will work on improving the algorithm as much as possible to account for as many input possibilities as time permits. After the notes are being accurately recognized, he will need to determine how to store the note information in a way that it can be processed and output to the LEDs.

Lastly, we will all need to work together to synthesize the individual systems into a single working product. This will involve us acquiring the keyboard we will be using, installing the customizations, interfacing with each other’s components and debugging the final machine. We anticipate that there will be many things we will be surprised by so we have set an early date for when each of our parts need to be completed and synthesis needs to start. Details on each of the tasks and approximate due dates can be seen in the Gantt chart below.

![](https://github.com/saltzmanj/keyboardguys/blob/master/www/proposal_gantt.png)

_Figure 4: Gantt Chart showing major tasks and their anticipated timelines._

## Expectations

We expect that by the end of the semester we will have a system that is functional enough to actually be useful. We want to deliver a fully functioning keyboard that can, at the least, read some sort of printed notes, translate them to the keys that need to be played, and properly light up the appropriate keys at the right time. However, we realize that this is a sophisticated machine vision task that has occupied researchers for years [3]. We think that having a simple recognition system that indicates quarter-notes on the C major scale at 120 bpm with >80% accuracy would merit a grade of “A”. Although this leaves quite a bit to be desired by the end user, it provides a very good foundation for future work. If we can accomplish this and still have time left over, any functional additional features such as adding multiple keys, recognizing accidentals, understanding duration, etc, would merit an A+.

![](https://github.com/saltzmanj/keyboardguys/blob/master/www/grade_table.PNG)

_Table 1: Grades and associated outcomes_

## References
[1] P. Cope, "Adult learning in traditional music," British Journal of Music Education, vol. 22, no. 2, pp. 125–140, Aug. 2005. [Online]. Available: https://www.cambridge.org/core/article/adult-learning-in-traditional- music/

[2]	Amazon, "Yamaha EZ-200 61 full-sized touch sensitive lighted keyboard bundle," in Amazon.com: Musical Instruments, Amazon, 1996. [Online]. Available: https://www.amazon.com/Yamaha-Full-Sized-Sensitive-Lighted-Keyboard/dp/B001FSJC5A. Accessed: Sep. 11, 2016

[3] R. Higgins, P. Hartley, and A. Skelton, “The Conscientious Consumer: Reconsidering the role of assessment feedback in student learning,” Studies in Higher Education, vol. 27, no. 1, pp. 53–64, Feb. 2002.

[4] A. Poulos and M. J. Mahony, “Effectiveness of feedback: the students’ perspective,” Assessment & Evaluation in Higher Education, vol. 33, no. 2, pp. 143–154, Apr. 2008.

[5] 	D. Bainbridge and T. Bell, "The Challenge of Optical Music Recognition," Computers and the Humanities, vol. 35, pp. 95–121, 2001.

[6] 	C. Gershenson, "Artificial Neural Networks for Beginners," 2008. [Online]. Available: https://arxiv.org/ftp/cs/papers/0308/0308031.pdfarXiv. Accessed: Sep. 11, 2016.

[7] 	K. Luther, "Fast, Accurate, and Brilliant: Realizing the Potential of Crowdsourcing and Human Computation," 2011. [Online]. Available: http://www.kurtluther.com/pdf/Luther_fast_accurate_crowdsourcing.pdf. Accessed: Sep. 14, 2016.

[8] 	National Instruments, "NI myRIO 1900- User Guide," in NI.com, 2013. [Online]. Available: http://www.ni.com/pdf/manuals/376047a.pdf. Accessed: Sep. 15, 2016.

[9] National Instruments, "Understand the priority-based scheduling model (real-time module) - LabVIEW 2012 real-time module help - national instruments," in NI ZONE, 2012. [Online]. Available: http://zone.ni.com/reference/en-XX/help/370622K-01/lvrtbestpractices/rt_priorities/. Accessed: Sep. 15, 2016.


**Converted to Markdown by @saltzmanj**