# Overview

The MATscope library is a MATLAB libray to control microscope image acquisition and data management. 

## Setting up a Microscope

Setting up the MATscope library on a microscope for the first time? Instructions on how to set your microscope and MATLAB up to use the MATscope library can be found here - [[Setup]].
	
## Using MATscope

### Starting up MATscope

After [setting up](Setup) MATscope to run on your microscope you will need to initialize an instance of the "Scope" class. 
First, make sure the MATscope library is [on the MATLAB search path](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html). 

* Initialize an instance of the "Scope". e.g. ``` Scp = Scope; ``` 

### Using MATscope

* [Protocol Definition](Protocol)

## Image Analysis

* Segmenting Images (to do)
* Results structure (to do)
* Experiments structure (to do)

## For developers

For users interested in further developing the MATscope library or integrating other MATLAB routines with the MATscope library the class details can be found in the [Developer Details](DeveloperDetails) section.


## To do list

* Write ScopeStartupFile documentation
* Make a createPositions option to just use the current location. 
* Need to test gridded imaging positions for Scp.createPositions

## Outstanding Questions
* Make Timepoints automatically initialized within scope?
* Is it necessary to have to save the "createEqualSpacingTimelapse" as the Scp.Tpnts?
* Are both the Chamber class and the Plate subclass necessary?
* What is the chamber directionXY for?
* Is position labels for createPositionFromMM required and is it automatically generated?