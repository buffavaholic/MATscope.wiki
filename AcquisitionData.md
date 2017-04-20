#AcquisitionData Class#

##Properites##

**Required**:

* Channel
    * *str* - micro-manager preset name
* Exposure
    * *double* - exposure time in ms 
  
**Optional**:

* Fluorophore
    * *str* - Fluorophore that the channel is measuring
* Marker
    * *str* - Protein or sub-cellular compartment the fluorescent label is targeted to
* Skip
    * *binary* - not sure if implemented. Default: 1
* dZ
    * *type?* - not sure
* Gain
    * *type?* camera gain
* Bin
    * Not fully implimented
  
##Methods##

**None**

###To do list###

* Check if Skip is implemented here
* Check if Gain is implemented
* Verify that Bin has not be implemented. 
* Figure out what dZ is for

###Links###
[[Home]]