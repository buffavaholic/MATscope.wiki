# Overview

The MATscope library is a MATLAB libray to control microscope image acquisition and data management. 

## Setting up a Microscope

Setting up the MATscope library on a microscope for the first time? Instructions on how to set your microscope and MATLAB up to use the MATscope library can be found here - [[Setup]].
	
## Using MATscope

### Starting up MATscope

After [setting up](Setup) MATscope to run on your microscope you will need to initialize an instance of the "Scope" class.
 
1. Make sure the MATscope library is [on the MATLAB search path](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html). 
1. Initalize an instance of your scope with the variable "Scp" in the command line. Since more likely than not you will have to make a Scope subclass for your specific lab and microscope, you will use your scope subclass function name to initialize Micro-manager. If not you would just call the "Scope" superclass.
	* e.g. ``` Scp = Scope; ``` or ``` Scp = ZhangScope1; ```
1. When you initialize the instance of your scope, Micro-manager will pop up and ask you for the configuration.
1. After selecting the correct configuration the Micro-manager GUI should come up and a MATLAB dialogue box will ask you to click ok once the Micro-manager GUI has fully loaded.
1. Click "OK" after the Micro-manager GUI has fully loaded.

### Using MATscope

The Micro-manager GUI gives you access to all of the features of micro-manager that you would have outside of MATLAB. 
But the reason to use MM inside of MATLAB is that it allows easier customization of imaging protocols, easier access to the metadata and the ability to more easily analyze the images inside of MATLAB.
To use the MATscope library you must follow these steps:

1. Use the MM GUI (set Channel, camera settings and activate the live view) to focus and find your field of view, if necessary.
1. [Set up your protocol script](Protocol)
1. Run your protocol

## Image Analysis

* Segmenting Images (to do)
* Results structure (to do)
* Experiments structure (to do)

## For developers

For users interested in further developing the MATscope library or integrating other MATLAB routines with the MATscope library the class details can be found in the [Developer Details](DeveloperDetails) section.


## To do list

- [ ] Write ScopeStartupFile documentation
- [ ] Make a createPositions option to just use the current location. 
- [ ] Need to test gridded imaging positions for Scp.createPositions
- [ ] Create "Running Protocol" wiki page.

## Outstanding Questions
* Make Timepoints automatically initialized within scope?
* Is it necessary to have to save the "createEqualSpacingTimelapse" as the Scp.Tpnts?
* Are both the Chamber class and the Plate subclass necessary?
* What is the chamber directionXY for?
* Is position labels for createPositionFromMM required and is it automatically generated?