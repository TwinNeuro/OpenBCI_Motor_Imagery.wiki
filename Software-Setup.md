All the software we use in this project is open source and free.

# OpenBCI Cyton firmware 
It is important to install the latest version of the OpenBCI firmware onto Cyton. Only versions from V3.1.0 have the required "marker" functionality. Follow the instructions to install the `OpenBCI_32bit_Library` together with the `OpenBCI_32bit_SD` and the `OpenBCI_Wifi_Master` libraries as outlined in the [OpenBCI Cyton Board Programming Tutorial](http://docs.openbci.com/Hardware/05-Cyton_Board_Programming_Tutorial)

# OpenBCI GUI

Download and install the latest OpenBCI_GUI from the [OpenBCI Software](http://docs.openbci.com/OpenBCI%20Software/00-OpenBCISoftware) page.

# Python (Anaconda)
The best way to install Python and all the libraries is by using Anaconda. Download it from the [Anaconda.org](https://www.anaconda.com/distribution/) main site. When we did this project MNE required Python 2.7 and all the notebooks were created on a Python 2.7 kernel. It would probably be very simple to update the notebooks to run on Python 3, but depending on you Python proficiency it is probably best to run the analysis in Python 2.7 first.  

Our suggestion is to download the Python 3.6 version of Anaconda and then to create a Python 2.7 environment using the OSX bash shell command `conda create -name py27 python=2.7`. See the conda [documentation](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for information on how to do this on other platforms.  

Be sure to select the `py27` environment in Anaconda ("`Applications On..`" dropbox) before launching Jupyter so that the right kernel is running.

# MNE

Follow the instructions on the [Martinos site](https://www.martinos.org/mne/stable/install_mne_python.html) to install the MNE library in the Python environment you chose above.

# SNAP Stimulus Presentation Software
A modified version of the SNAP Stimulus Presentation Software supporting markers can be downloaded from [here]{**insert links to the modified version**}

# Download this repository

Download or Clone the [NeuroTwin/OpenBCI_Motor_Imagery](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery) repository to your computer.  This repo contains sample data files and Jupyter Notebooks of all the analyses 
