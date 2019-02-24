All the software we use in this project is open source and free.

# OpenBCI Cyton firmware 
It is important to install the latest version of the OpenBCI firmware onto Cyton. Only versions from V3.1.0 have the required "marker" functionality. Follow the instructions to install the `OpenBCI_32bit_Library` together with the `OpenBCI_32bit_SD` and the `OpenBCI_Wifi_Master` libraries as outlined in the [OpenBCI Cyton Board Programming Tutorial](http://docs.openbci.com/Hardware/05-Cyton_Board_Programming_Tutorial)

# OpenBCI GUI

Download and install the latest OpenBCI_GUI from the [OpenBCI Software](http://docs.openbci.com/OpenBCI%20Software/00-OpenBCISoftware) page.

# Python (Anaconda)
The best way to install Python and all the libraries is by using Anaconda. Download it from the [Anaconda.com](https://www.anaconda.com/distribution/) main site.   

Our suggestion is to download the Python 3.X version of Anaconda as your base Python environment.

# MNE

Follow the instructions on the [Martinos site](https://www.martinos.org/mne/stable/install_mne_python.html) to install the MNE library.  If you follow the process on this site, you will create a custom Python environment called "mne" with all the correct dependencies installed.

### PyRiemann
PyRiemann is an amazing algorithm developed by Alex Barachant. It uses Riemannian geometry applied to the covariance matrix of the EEG signals to classify thoughts - with remarkable results! (Spoiler alert: this algorithm is like a new superpower - it was far superior to the Common Spatial Patterns classifier used in most imagery studies.  More about this later in the Analysis section).

The PyRiemann library must be installed in the same environment as the MNE library. To do this activate the "nme" environment in a terminal window:

`conda activate mne`

Then install the library

`pip install pyriemann`

# SNAP Stimulus Presentation Software
SNAP is a simple Stimulus Presentation system written by Christian Kothe when he worked at the Schwartz Center for Computation Neuroscience at UCSD. Despite being quite powerful, the SNAP code is quite simple to understand and modify.  A modified version of the SNAP Stimulus Presentation Software supporting markers can be downloaded from the [TwinNeuro]{**insert links to the modified version**}

SNAP requires Python 2.7 to run.  Create a Python 2.7 environment by running the following in the command line of a terminal (Mac OSX):

`conda create --name py27 python=2.7`

This will create a Python 2.7 environment called "py27" that you can use by activating it through the command line command

`conda activate py27`

SNAP also requires the Panda3D graphics library.  Once you have activate py27 download and install Panda3D with:

`pip install Panda3D`

SNAP will now be ready to run. You can test SNAP by running the following command from the SNAP home folder   
`python launcher.py`


# Download this repository

Download or Clone the [NeuroTwin/OpenBCI_Motor_Imagery](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery) repository to your computer.  This repo contains sample data files and Jupyter Notebooks of all the analyses 