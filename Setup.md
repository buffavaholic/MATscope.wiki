#Initial set up of MATscope#

##Install Requirements ##
MATLAB (v2015a or later): 

This library is developed for use in MATLAB so obviously MATLAB must be installed. 
Development of the MATscope library has been developed using MATLAB 2015a. 
Thus we recommend use of 2015a or later. 

Micro-manager (v1.4.15-v1.4.23):

Currently this code is supporting micro-manager versions 1.4.15 to 1.4.23. 
Some work has been done to try to make it compatible with v2.0 but is not completed.
Download the appropriate [Micro-manager version](https://micro-manager.org/wiki/Download%20Micro-Manager_Latest%20Release) and install micro-manager on the computer in a location with no spaces in the file name (e.g. "C:\Micro-Manager-1.4\").
Micro-manager is free to download but it is currently maintained by [Open Imaging](https://open-imaging.com) and purchasing of a micro-manager service program is recommended to maintain the development of micro-manager (https://open-imaging.com/services)

##Configure Micro-manager##
Set up micro-manager (MM) for your given microscope setup: 

1. Add all of the components (e.g. camera, microscope base, stage, etc.)
2. Create a channel group in MM that controls all the components necessary to specify the excitation and emission configuration (e.g. filter wheels, scope cube turret, light source, etc.). This "Group" is used in MATscope to change between different imaging channels. 
3. Add channel presets that specify your different imaging channels (e.g. DAPI, Cy5, GFP, etc.)
4. Test that this channel group and presets are able to properly control your microscope.

##Configure MATLAB##
1. Add the java library to MATLAB's javapath. Follow the instructions on the bottom of [Micro-manager's MATLAB configuration](https://micro-manager.org/wiki/Matlab_Configuration).
2. Modify the "ScopeStartupForReference.m" to have to correct path to the installation location for micro-manager, images base path, and other components required in the file and save the file as "ScopeStartup.m".
3. Add the MATscope library to the MATLAB path. This can be done manually every time MATLAB is started up or the folder can be added to the [MATLAB startup path](https://www.mathworks.com/help/matlab/matlab_env/add-folders-to-matlab-search-path-at-startup.html).

##Next Steps##
* Configure ScopeStartup.m
* Initialize an instance of the scope

###Links###
[[Home]]
