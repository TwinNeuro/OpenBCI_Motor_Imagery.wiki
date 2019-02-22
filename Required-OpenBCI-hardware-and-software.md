
OpenBCI Cyton is an amazing piece of hardware. Connor Russamano and his team have created an amazing device that, when used correctly, can produce results similar to expensive equipment used by universities and labs costing significantly more than $100,000. If you have doubts, read [this](https://hal.inria.fr/hal-01278245/document) paper by Frey that evaluated the OpenBCI amplifier in a laboratory setting.

The OpenBCI system does, however, have a few limitations that must be considered, but nothing that cannot be overcome.  

Here are some things to consider:
1. For multi-class motor imagery projects 8 channels are not enough for good results, you will need the Cyton Daisy board to give you 16 channels
1. The bluetooth wireless connectivity is great for many applications, but the data throughput can only support 8 channels at 250Hz sampling rates and 16 channels at 125Hz.  Unfortunately, this not fast enough to support 16 channels at 1000Hz we used. 
1. When we did our project the Wifi board was very new and the creator AJ Keller (@pushtheworld) was working hard to perfect it. We never figured out whether it was our Wifi network that would glitch, or the firmware/board, but we could not rely on the Wifi channel to stream the data reliably during the experimental data collection process. As a result we used the SD Card functionality to save clean data at high sample rates. 
1. To support the analysis and generation of the classifier, it is necessary to insert "markers" into the EEG data to signal the timing and the class of the task that the subject is executing.  To accomplish this we extended the functionality of the OpenBCI_32_bit firmware to support "markers" sent to the board using UDP over Wifi.  (These changes were included into official firmware from V3.1.0 and the latest OpenBCI GUI). This means that you need to use a Wifi shield with the OpenBCI Cyton.

The hardware require for this project is:
![Required hardware is OpenBCI Cyton with Daisy module, Wifi shield and headset](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/RequiredHardware.png)

## Software setup
There is no single piece of software that can be used for the entire project.  A big part of the challenge we experienced is choosing the right components that could work together.  One of our requirements was to find components that were as far as possible 1) open source and 2) Python based. After lots of experimentation, this is what we chose.

### Data collection
Our setup for the data collection phase is illustrated in the figure below:
![](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/DataCollectionSetup.png)

We used the open source SNAP stimulus presentation software written by Christiaan Kothe of the SCCN at UCSD because:
1. It is written in Python
1. It does the basics well
1. It was easy to extend to add UDP markers that we could use with OpenBCI

We used the OpenBCI_GUI to control and monitor the experiment.  We used the SD Card to save the EEG signals as we found it very reliable (when a correctly formatted SD card is used!)

### Analysis and development of the classifier
We used the [Anaconda](https://www.anaconda.com/distribution/) distribution of Python and the Jupyter notebook for analysis platform. 

Deciding to use [MNE](https://martinos.org/mne/stable/index.html) for the EEG data processing was probably the best choice we made (apart of course from our decision to use OpenBCI!)  Not only is MNE amazing software, but we found people in the MNE community to be super-helpful and friendly.  Just look at the footer on the official [MNE website](https://martinos.org/mne/stable/index.html) for the list of impressive organizations contributing to the code (MIT, Harvard and MGH are just the start!)  Also, MNE links seamlessly into the other powerful Python analysis packages - like Scikit-learn.

### Real-time Classification
Initially we were really stuck trying to find a way to stream the real-time EEG signals to a Python program that would do the classification and drive the Tetris game we wanted to play.   However, AJ Keller (@pushtheworld) came to our rescue and introduced us to OpenBCI_Electron_Hub that he was in the process of developing. OpenBCI_Electron_Hub is a NodeJS application that connects to the Cyton board with the Wifi shield and publishes the data on a ZeroMQ message bus.  The data can be easily read from the bus by a Python app that subscribes to the same bus.  

Once we had the real-time data in Python, we could use the classifier developed earlier.






