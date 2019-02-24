Before we dive in, let's reflect on what we are trying to do.  

Our goal is to develop a EEG classifier that will take in a stream of real-time EEG signals from the OpenBCI Cyton headset and classify the signals according to the motor imagery "thought".  The output of this EEG classifier can be connected up to a device or an application to do something useful.

This is represented in the figure below where the EEG data stream from a subject is analyzed by a classifier which predicts that the thought is of Class 2 or "right-arm":
![Picture of EEG data being classified into one of four thought classes](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/TheEndGoal.png)

The work to get to this point is best described as three steps.  The following figure shows the steps and the topics covered by this wiki:
![Three steps in a Motor Imagery project](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/StepsinBCIMIClassification.png)

This wiki will attempt to provide guidance on all the bullet points under each step.

## Data collection
To create this EEG classifier we need train it on data from the subject.  This is achieved though a process of "stimulus presentation" and data collection.  What this means is that the subject is presented with a series of randomized motor imagery tasks (like "imagine lifting a heavy weight with your left hand").  These tasks are called "thought classes" or "target classes" when training the classifier.  In our project we used four classes ('left-arm', 'right-arm', 'left-ankle', 'right-ankle').  While the subject executes the motor imagery task, the associated EEG signals are recorded along with the class.  The data gathering process is typically broken up into trails, with each trial recording between 10 and 50 tasks.  We found that for effective classification we needed more than 100 tasks per class to get good discrimination between classes.

The section [Experimental EEG Data Collection](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/wiki/Experimental-EEG-data-collection) goes into some detail describing the setup and process we used.

## Analysis and developing the classifier
Once we have enough raw EEG data with class labels we can start the process of developing the EEG classifier.  For us this was an iterative process, as we struggled with the realities of real-world experimentation. We hope that this guide will help you avoid much of this frustration.  

The process of developing the classifier is typically divided into three steps:
1. Preprocessing - cleaning and preparing the data for analysis
2. Feature extraction - analyzing the streams of EEG voltages and extracting "useful" information
3. Model generation - using a process of cross-validation to train the EEG classifier using one of the classification algorithms.

See the section [Data analysis and development of the classification model](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/wiki/Data-analysis-and-development-of-the-classification-model) for details on the process that worked for us.  

## Real-time classification
The hard part is now done.  All that remains is to package the EEG classifier in a program that will read a stream of real-time EEG signals and merrily produce a string of classifications in real-time.

The section [Implementing real-time classifier in Python][(https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/wiki/Implementing-a-real-time-classifier) gives much more detail on how we used the classifier model developed above to let the user play a simple game of Tetris (sort of!)

The best place to go from here is [Experimental EEG Data Collection](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/wiki/Experimental-EEG-data-collection).
