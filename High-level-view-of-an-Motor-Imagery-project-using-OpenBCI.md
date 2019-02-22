Before we dive in, let's reflect on what we are trying to do.  

# High level view of the challenge
Our goal is to develop a EEG classifier that will take in a stream of real-time EEG signals from the OpenBCI Cyton headset and classify the signals according to the motor imagery "thought".  The output of this EEG classifier can be connected up to a device or an application to do something useful.

This is represented in the figure below:
![Picture of EEG data being classified into one of four thought classes](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/TheEndGoal.png)

The work to get to this point is best described as three steps:

![Three steps in a Motor Imagery project](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/StepsinBCIMIClassification.png)

## Data collection
To create this EEG classifier we need train it on data from the subject.  This is achieved though a process of "stimulus presentation" and data collection.  What this means is that the subject is presented with a series of randomized motor imagery tasks (like "imagine lifting a heavy weight with your left hand").  These tasks are called "thought classes" or "target classes".  In our project we used four classes ('left-arm', 'right-arm', 'left-ankle', 'right-ankle').  While the subject executes the motor imagery task, the associated EEG signals are recorded along with the class.  The data gathering process is typically broken up into trails, with each trial recording between 10 and 50 tasks.  

## Analysis and developing the classifier
Once we have enough data we can start the process of developing the EEG classifier.  For us this was an iterative process, as we struggled with the realities of real-world experimentation. We hope that this guide will help you avoid much of this frustration.  

The process of developing the classifier is typically divided into three steps:
1. Preprocessing - cleaning and preparing the data for analysis
2. Feature extraction - analyzing the streams of EEG voltages and extracting "useful" information
3. Model generation - using a process of cross-validation to train the EEG classifier using one of the classification algorithms.

## Real-time classification
The hard part is now done.  All that remains is to package the EEG classifier in a program that will read a stream of real-time EEG signals and merrily produce a string of classifications in real-time.

# How this works with OpenBCI Cyton
OpenBCI Cyton is an amazing piece of hardware. Connor Russamano and his team have created an amazing device that, when used correctly, can produce results similar to expensive equipment used by universities and labs costing significantly more than $100,000.  The OpenBCI system does, however, have a few limitations that must be considered, but nothing that cannot be overcome.  

Here are some things to consider:
1. For multi-class motor imagery projects 8 channels are not enough for good results, you will need the Cyton Daisy board to give you 16 channels
1. The bluetooth wireless connectivity is great for many applications, but the data throughput can only support 8 channels at 250Hz sampling rates and 16 channels at 125Hz.  Unfortunately, this not fast enough to support 16 channels at 1000Hz we used. 
1. When we did our project the Wifi board was very new and the creator AJ Keller (@pushtheworld) was working hard to perfect it. We never figured out whether it was our Wifi network that would glitch, but we could rely on the Wifi channel to stream the data reliably during the experimental data collection process. As a result we used the SD Card functionality to save clean data at high sample rates. 
1. To support the analysis and generation of the classifier, it is necessary to insert "markers" into the EEG data to signal the timing and the class of the task that the subject is executing.  To accomplish this we extended the functionality of the OpenBCI_32_bit firmware to support "markers" sent to the board using UDP over Wifi.  (These changes were included into official firmware from V3.1.0 and the latest OpenBCI GUI). This means that you need to use a Wifi shield with the OpenBCI Cyton.

Our setup for the data collection phase is illustrated in the figure below:
![](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/DataCollectionSetup.png)



 

High level picture and description of the process:

1: Data gathering

2: Analysis and classification model generation

3: Real-time classification


