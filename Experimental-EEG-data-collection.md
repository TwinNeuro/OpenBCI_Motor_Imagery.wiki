In our experience, the success of the motor imagery project depends primarily on three things:
1. collecting good quality annotated EEG data
1. collecting good quality annotated EEG data
1. collecting good quality annotated EEG data!!!

OK, we made the point.  As you will see this quite a complex process.  In our project we had to iterate through the entire data collection - analysis cycle at least three times as we discovered problems rooted in the way we collected data in the beginning.  We hope this guide will help you to avoid most of the issues that we learned the difficult way.

Outline for this section:
1. Summary of the process
1. Overview of the experimental setup
1. Setting up OpenBCI_GUI
1. Using the SNAP stimulus presentation software
1. Tips for collecting good quality data
1. Conducting and monitoring the experiment
1. Guidelines for effective motor imagination

## Summary of the process
Data is collected by a subject with an OpenBCI EEG headset sitting comfortably in front of computer monitor with a stimulus presentation program running, as illustrated below:
![](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/DataCollectionSetup.png)
The stimulus presentation program typically presents instructions to the subject before looping into a sequence of presenting motor imagery tasks for about five seconds and then pausing for about five seconds to give the subject a chance to rest, relax and prepare for the next task. 

During this process, the experiment operator monitors the live EEG stream on OpenBCI_GUI to ensure that all the data being collected is valid by monitoring four things:
- the electrodes are making good contact with the subjects scalp
- the EEG signals are clean and noise is minimized
- the data is being saved to the SD Card
- the markers are being inserted into the data stream

We found that 30 or 40 tasks was about the most that our subject could handle per trail.  Between trials the subject would rest for 2 to 5 minutes before the next trial was started.

## Overview of the experimental setup
### Presentation and data gathering
The figure above corresponds with our experimental setup.  We used a single computer with a second monitor to run the SNAP presentation software and the OpenBCI_GUI.  The second monitor was positioned in front of the subject. 

The figure below shows how the marker system works.

![](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/HowMarkersWork.png)  

1. The SNAP software sends a UDP packet with the marker number to the IP address of the computer running OpenBCI_GUI.  If this is the same computer use the localhost ip of 127.0.0.1.  
2. The OpenBCI_GUI receives the marker and immediately sends it to the OpenBCI Cyton board over the Wifi link
4. the OpenBCI firmware inserts the marker into the data stream
5. The EEG data streamed back to the OpenBCI_GUI will have the marker in Channel 17

We wrote a Marker Widget which is now included in OpenBCI_GUI to setup the marker functionality (listening port number) and to display the markers as they are received in the EEG data stream.

[insert a picture of the GUI with markers]()  

## Setting up OpenBCI_GUI

{Caitlin to document the options to start up OpenBCI_GUI and how to setup the marker widget
Points to include:
1. setting up the saving to the SD Card
1. checking the electrode resistances 
1. setting the filter parameters to check the quality of the data
1. Checking that the Cyton board is saving to the SD Card
1. Checking that the markers are being received.
}

## Using the SNAP stimulus presentation software
Download SNAP from the [TwinNeuro Github](https://github.com/TwinNeuro) repository.  This version of SNAP has some modifications that enable markers to be inserted into the OpenBCI data.  

SNAP must be run in a Python 2.7 environment.  If you followed the instructions under the [Software Setup](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/wiki/Software-Setup) section you can activate this environment by typing the following in a terminal:  
`conda activate py27`

To see how SNAP works start up OpenBCI_GUI enter the following at the command line:  
`launcher.py --module MotionandThoughts --udpmarker True --ipaddress 10.0.0.20 --udpport 51000` 

(OpenBCI_GUI must be open to create the UDP listening port)

This is a very basic implementation of the SNAP fuctionality. To make your own experiment do the following:
1. Copy and rename `MotionandThoughts.py` in the `SNAP/src/modules` directory (for example 'yourstudy.py')
1. Create a new folder with same name as your module in the `SNAP/src/studies` directory ('yourstudy')
1. Copy all the images, videos and sound files you plan to use into this directory
1. Edit your new module ('yourstudy.py') to present the stimuli you wish

You will notice the line `self.marker( [INSERT_MARKER_NUMBER] )` just before each new stimulus. This line will send the marker to the OpenBCI_GUI over UDP

This is an example of a very minimal SNAP implementation. Refer to the `SNAP/docs` folder in the downloaded repository to learn about the full functionality.


## Tips for collecting good quality data
Here are some tips that we hope will save you a lot of time:
1. The headset must be correctly positioned with low resistance on all the electrodes.  Our subject had long hair and it often took us up to 10 minutes to set up the headset correctly. 
1. All the channels must be stable and display good data before the experiment starts
1. The subject must take care not to move quickly or jerk their head, which could mess up the quality of the connection between electrodes and the scalp
1. Try to find a place as far away as possible from any appliance that uses a lot of current.  We found that some of data sets taken on the same day had very different levels of noice.  We believe it was due to a large central heating fan in the attic above where we were conducting the experiment.
1. Make sure that the SD Card is writing.  We found that the SD Card functionality is very persnickety and we would sometimes do an entire experimental trail only to find that nothing was saved!  Watch for the flashing blue LED on the back of the Cyton.  If it is not flashing it is not writing. (P.S. We found some SD cards to be much more reliable than others - stay away from SanDisk 16GB cards - and format the card with official SD Card Association formatter available as a download. )


## Conducting and monitoring the experiment
{Caitlin to add tips here}
## Guidelines for effective motor imagination
{Jacqui to add her tips here}