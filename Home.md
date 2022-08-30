# ColonySelector 
A Gui for semi-automated colony counting and also fix the clustering by hand. It relies on PyQtGraph, a pure-Python graphics library, for fast manipulations of the data.

## Requirements
All packages needed to run the Gui are in environment.yml. You can set up an environment for the Gui with the following command line:
For Windows make sure you use the Anaconda Prompt.

```bash
conda env create -f path/to/environment.yml 
```

Now activate the environment:

```bash
conda activate ColonyEnv
```

For some reason PyQt5 needs to be pip installed: [link](https://stackoverflow.com/questions/18042919/how-to-install-pyqt5-on-a-new-virtualenv-and-work-on-an-idle)

```bash
pip install PyQt5
```

Make sure you are using Python 3.8+ (the environment create will satisfy this): 

```bash
python --version
```

## Optional
Images can be converted from .tif to .jpg to reduce the size and improve speed. To do this run [convert_jpg.py](https://github.com/SydShafferLab/ColonySelector/blob/master/convert_jpg.py) by changing the path to path/to/tif/folder/*.tif. Viewing the image while selecting colonies is preferred but optional, as is explained in "How to Run?".


## How to Run?

The data needs to be saved as a two column (x,y) dataframe with .pkl format. Some clear examples can be found in the pandas API reference [here](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_pickle.html). Use the test_data to get the Gui running and as a template. Open the Gui.py and go to the "User defined Paths:" and change the paths to the test_data. If you are on a Windows use "C:/path/to/test_data" format, this will avoid errors. 



https://user-images.githubusercontent.com/72091062/187483954-9b96bf18-1ae9-4844-8a69-d637ff9c9971.mov

[spin_im.mov](https://github.com/SydShafferLab/ColonySelector/blob/master/Extra/images/spin_im.mov)

![alt text](https://github.com/SydShafferLab/ColonySelector/blob/master/Extra/images/spin_im.mov)

To run the Gui:

```bash
python path/to/ColonySelector_Gui.py
```

You should now see the Gui! For information on how to use the Gui go to [How to use?](https://github.com/SydShafferLab/ColonySelector/wiki/Page_1).

![alt text](https://github.com/SydShafferLab/ColonySelector/blob/master/Extra/images/Gui.png)
