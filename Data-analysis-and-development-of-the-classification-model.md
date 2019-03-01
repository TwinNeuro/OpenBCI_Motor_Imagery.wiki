Now that you have one or more OpenBCI HEX data files on a Micro SD Card the data analysis can begin!

We organized our data analysis into four steps:
1. Data loading and filtering
1. Preprocessing (in MNE)
1. Feature extraction (in MNE)
1. Training and validating the classifier (in MNE)

## 1. Data loading and filtering
It is always a good idea to have a good look at your data before starting the analysis.  This step comprised of six tasks:
1. loading the data in HEX format from the SD Card and converting it Volts
1. removing the DC bias (high-pass filtering)
1. Low-pass filtering to remove all the high frequency components
1. Applying a notch filter to fully remove the 60Hz mains noise
1. Create a mne.raw object from the data by adding metadata and applying a montage
1. Save the mne.raw object in raw.fif format for analysis in MNE

See the Juptyter notebook [Preprocessing-filtering.ipynb](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/Preprocessing-Filtering/Preprocessing-Filtering.md) for an overview of the experimentation and development of the above process. 

The process developed in this notebook was implemented in the Jupyter notebook [1-LoadandPreprocess-Final.ipynb](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/1-LoadandPreprocess-Final.md) (see the /src/ folder in repository for the source code)

The last step of this processes opens up a MNE interactive chart to view the data 
![](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/images/MNE_InteractiveGraph.png)

## 2. Preprocessing in MNE
Now that the filtered data is in MNE format it can be preprocessed in MNE.

The steps are:
1. For each individual trial:
  1. Load the file into `raw` structure
  1. Checking and cleaning
     1. Statistical inspection of the data
     1. Visual inspection of the data (histogram plots)
     1. Annotating all bad data (out of limits)
  1. Extract the epochs
  1. Drop all epochs with bad data

See the example Jupyter notebook is [2-Data analysis process-Jacqui-Proto3-Final-Example.md](https://github.com/TwinNeuro/OpenBCI_Motor_Imagery/blob/master/docs/2-Data%20analysis%20process-Jacqui-Proto3-Final-Example-2/2-Data%20analysis%20process-Jacqui-Proto3-Final-Example.md).  The source code is in the `/src/` folder [here ### insert link]()