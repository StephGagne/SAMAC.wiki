This page explains the many options for creating a SAMAC cloud instance.

# Initialization
To create cloud instances, users must use the __ init __ function by calling:      
`import Cloud`    
`c=Cloud.Cloud(data,title,units,times,sizedist)`  

In this case 'c' is our cloud instance (any other name for c would also work), and the input data are:   
data: format of c.data    
title: format of c.dttl    
units: format of c.dunit    
times: format of c.times    
sizedist: format of c.sd    
See the [SAMAC cloud structure](?) for detail on formats 

data, title and units must be passed for the initialization to be successful. 
'times' can be a dictionary with empty arrays:   
    times={    
        "abovecloud": np.zeros((0,2)),   
        "belowcloud": np.zeros((0,2)),   
        "cloud": np.zeros((0,2)),   
        "horicloud": np.zeros((0,2)),     
        "verticloud": np.zeros((0,2))    
           }  
'sizedist' can be an empty list sizedist=list() 

After initialization or any changes made to the cloud instance, it is recommended to save the instance to be able to reload it in a later session. 

# Options for populating the structure 
There are several possible ways to populate the cloud instance's structure. Most likely, a user will use a combination of the options below: 

1. Using SAMAC's companion loading software (creates the cloud instance). 
2. Filling in the structure manually (once the cloud instance is created). 
3. Using methods (once the cloud instance is created). 

An example of creation of a SAMAC cloud from data files can be found [here](https://github.com/StephGagne/SAMAC/wiki/Example:-Creating-and-Populating-a-SAMAC-Cloud).

## 1- Using SAMAC's companion loading software. 
    
A data loading software is published along with SAMAC (Read_CreateClouds.py with CloudDataSorter.py) that guides the user through locating the most important data and conforming their titles to SAMAC's requirements, preparing the basic aircraft data and size distributions to fit SAMAC's structure, initializing the cloud instance (there is no need to call Cloud.Cloud), fill the c.desc structure, and save the source files' path and name. 
    
The software is optimized to handle the programmer's data sets and it is very likely that users will have to adapt the software to be able to handle their own data formats. 
    
To try the software, simply type this line in the IPython shell:    
`%run Read_CreateClouds.py`
    
Modifications can be made in files Read_CreateClouds.py and CloudDataSorter.py. It is recommended that users do not modify the contents of plotcloud.py because routines in this file are also used by SAMAC. If modifications need to be made, it is rather recommended to make a copy of the code and use the modified copy with a different method name.   
Example:    
`def plotcloud2_copy: `   
`Modified code here`

## 2- Filling in the structure manually.    
A user can also fill the structure manually following the formats described in [SAMAC cloud structure](https://github.com/StephGagne/SAMAC/wiki/SAMAC-cloud-structure). This means preparing the data in the right format, initializing the cloud, and populating the rest of the structure by assigning data to the structure. 
    
## 3- Using methods. 
Some methods in SAMAC have for purpose to alter the cloud instance's content. These methods are listed here: 
* add2basic: adding general data (to c.data or to c.extradata depending on the time stamp).
* describe: giving qualitative descriptives to the cloud 
* addsizedistxl: adding a size distribution from an excel file 
* addsizedist: adding a size distribution from a text file 
* defheight: lower and upper estimates for cloud base and top height 
* defBGheight: best guesses for cloud base and top height 
* lwcflag: quality flags of LWC profiles compared to adiabatic LWC 
* timechange: add, delete a manoeuvre, or change the times of an existing one 
* MaskData: quality control, removing unwanted data 


***

Return [Home](https://github.com/StephGagne/SAMAC/wiki)