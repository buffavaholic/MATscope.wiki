#Scope Class#

The Scope class is the primary class for the MATscope library and is responsible for initializing the connection with micro-manager.

##Contents##

* [Properties](#markdown-header-properties)
    * [Micro-manager properties](#markdown-header-micro-manager-properties)
	* [User and Project Info](#markdown-header-user-and-project-info)
	* [Acquisition managament properties](#markdown-header-acquisition-managament-properties)
	* [Imaging configuration proerties](#markdown-header-imaging-configuration-proerties)
    * [Acquisition information](#markdown-header-acquisition-information)
	* [Timing](#markdown-header-timing)
	* [Image size](#markdown-header-image-size)
	* [Color conversions](#markdown-header-color-conversions)
	* [Plate configuration](#markdown-header-plate-configuration)	
	* [Enforcement of metadata policy](#markdown-header-enforcement-of-metadata-policy)	
	* [Save images properties](#markdown-header-save-images-properties)
* [Methods](#markdown-header-methods)
    * [Direct user oriented](#markdown-header-direct-user-oriented)
	* [Internal methods](#markdown-header-internal-methods)
* [Events](#markdown-header-events)
	
##Properites##

Nearly all of these properties are either populated upon startup or modified by passing parameters in through methods. 

###Micro-manager properties###

* mmc
    * *obj* - pointer for micro-manager core object
* studio
    * *obj* - pointer for micro-manager studio object
* gui
    * *obj* - pointer for micro-manager gui object
* LiveWindow
    * *handle* - handle for micro-manager live window, can also be used to trigger image snap
* frameID
    * *double* - pointer for micro-manager core object
	    * Default: 0

###User and Project Info###

* Username
    * *str* - Name reference for each user. 
* Dataset
    * *str* - Name of this specific dataset/experiment.
* Project
    * *str* - Name of the over-arching project that this imaging dataset is a part of.
* ExperimentDescription
    * *str* - Free form description of the experiment to be saved in the Metadata for this experiment.

###Acquisition managament properties###

* openAcq
    * *cell array* - An array of the names of acquisitions that have been generated.
* currentAcq
    * *double* - counter to keep track of the acquisition number so that the next acquisition can be given a new number.
	    * Default: 0
* CurrentDatastore
    * *?* - not sure if used

###Imaging configuration proerties###

* Binning
    * *double* - Integer defining the camera acquisition binning configuration. Can be 1, 2, 4 or 8. Note: currently not impimented.
	* Default: 1
* Objective
    * *char* - Label of the current objective engaged on the microscope.
* ObjectiveOffsets
    * *struct?* - not sure where defined?
	
###Acquisition information###

* SkipCounter
    * *double* - running counter keeping track of position index to be able to skip positions.
	    * Default: 0
* Pos
    * *Positions Class* - Pointer to [[Positions]] Class that is initalized upon scope startup. Used to define, keep track of and edit imaging positions.
* Tpnts
    * *Timepoints Class* - Pointer to the [[Timepoints]] Class. **Should be initialized with the scope class**
* MD
    * *Metadata Class* - Pointer to the current [[Metadata]] Class. 
* AllMDs
    * *Vector* - Vector of pointers to Metadata classes that have been used in this session.
* acqshow
    * *str* - Defines how images are shown during acquisition.
	    * Default: 'single'
		* Options:
			* 'single'  - Shows the last image acquired. This is the most used and debugged option.
			* 'multi'   - Uses micro-manager GUI to show all channels and timepoints. Tends to run out of memory and slows acquisition down.
			* 'channel' - Displays each channel seperately. Not fully tested.
* acqsave
    * *boolean* - Specifies is images should be saved during acquisition.
	    * Default: true			

###Timing###

* Tic
    * *Serial date number* - Timing parameter to act as start of clock

###Image size###	
	
* Width
    * *Double* - Width, in pixels, of the acquired image. Populated from the mmc.
* Height
    * *Double* - Height, in pixels, of the acquired image. Populated from the mmc.
* BitDepth
    * *Double* - Bit depth of the acquired image, e.g. 16 bit. Populated from the mmc.
* PixelSize
    * *Double* - Size of a pixel in micrometers. Populated from the mmc.
	
###Color conversions###

* Clr
    * *1x3 double* - A single color array for a given channel. 
* ClrArray
    * *Struct of 1x3 double* - Structure to be able to simplify specifying colors by text instead of numbers. Specified upon Scope startup.  

###Plate configuration###

* Chamber
    * *Chamber Class* - Pointer to the chamber is being used on the microscope. A default chamber is specified in 'ScopeStartup.m'
	
###Enforcement of metadata policy###

* EnforceEmptyWell
    * *boolean* - Flag to specify if an image in each channel should be collected in an empty well as a control.
	    * Default: false
* EnforcePlatingDensity
    * *boolean* - Flag to specify if the plating density for each position must be specified in the metadata.
	    * Default: false	

###Save images properties###

* AllAcqDataUsedInThisDataset
    * *?* - Collection of all of the AcqData used in this given dataset
* AcqData
    * *AcquisitionData Class* - 
* FrameCount
    * *Double* - 
* basePath
    * *str* - 		
* TimeStamp
    * *cell array* - n x 2 array recording all actions performed in MATscope with the first column being descriptors and the second column being timestamps.	

###Pause###

* Pause
    * *boolean* - flag to identify if the acquisition has been paused. Not sure if this has been used at all (not used in queued acquisition)
	    * Default: false

###Autofocus###		
	
##Methods##

###Direct user oriented###


###Internal methods###

##Events##



###To do list###
* Check if CurrentDatastore property is used
* is openAcq used?
* is set.Objective generalized/ still used?
* where is ObjectiveOffsets defined? is it still used?
* Tpnts should be initialized upon startup
* Is acqsave actually used now? Need to check what the inputs are for Scp.gui.openAcuisition.
* Check units of Width, height, and bit depth. 
* Verify why the PixelSize is divided by .7 in the get.PixelSize method for optovar = 1;
* Moved Temp/Humidity sensor properties to the end.

###Links###
* [[Home]]
* [[DeveloperDetails]]