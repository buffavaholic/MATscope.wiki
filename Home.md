#Overview#

The MATscope library is a MATLAB libray to control microscope image acquisition and data management. 

#Setting up the first time#

* [[Setup]]
    * [ScopeStartup.m configuration](ScopeStartupFile)
	
#Using MATscope#

##Starting up MATscope##

* Initialize an instance of the "Scope". e.g. ``` Scp = Scope; ``` 

##Using MATscope##

* [Protocol Definition](Protocol)

##Analyzing Images##

* Segmenting Images (to do)
* Results structure (to do)
* Experiments structure (to do)

#For developers#

For users interested in further developing the MATscope library or integrating other MATLAB routines with the MATscope library the class details can be found in the [Developer Details](DeveloperDetails) section.


###To do list###
* Write ScopeStartupFile documentation
* Make a createPositions option to just use the current location. 
* Need to test gridded imaging positions for Scp.createPositions

###Outstanding Questions###
* Make Timepoints automatically initialized within scope?
* Is it necessary to have to save the "createEqualSpacingTimelapse" as the Scp.Tpnts?
* Are both the Chamber class and the Plate subclass necessary?
* What is the chamber directionXY for?
* Is position labels for createPositionFromMM required and is it automatically generated?