# Introduction
SAMAC is based on object-oriented programming. The methods (description available in [SAMAC methods and properties](?)) are linked to these objects. As for any object-oriented program, objects must be created. In this case, objects are airborne measurements of clouds. Each measured cloud in stored in a cloud instance (an instance of the cloud object). For methods and properties to work on the object, the data must be organized following a known structure. In this file, the structure of SAMAC's cloud objects is described. 

# Creating a cloud instance
Creating a cloud instance is done by initializing a cloud. To initialize, one must first import the Cloud object program in SAMAC: 
    import Cloud 
The function __ init __ to initialize a cloud instance is called with this line of code:
 
`MyFirstCloud=Cloud.Cloud(data,title,units,times,sizedists) `

The initial input data in the parentheses must follow strict structures which are described in the structure section below: 
* data: format of c.data 
* title: format of c.dttl 
* units: format of c.dunit 
* times: format of c.times 
* sizedist: format of c.sd 
For more information on how to create cloud instances can be found [here](https://github.com/StephGagne/SAMAC/wiki/How-to-create-a-SAMAC-cloud). 

# Cloud object Structure
To be able to use SAMAC, the data must be placed in predefined structures. The expression 'populating the structure' used in SAMAC's documentation means putting data in the right format and the right place in this predefined structure. 
 
# Structure
***
### c.data (2d numpy array or masked array). 
Main or basic data. Table with time and corresponding data. The position of the aircraft (lon, lat, altitude, speed, etc.). All the data in this section should share the same time stamp. Any other data that shares the same time stamp should be in this section, in the same table. Each quantity is a row vector. 
### c.dttl (1d list of strings). 
Corresponding titles or descriptions of the basic data found in c.data (ex. ['time','altitude',...]). 
### c.dunit (1d list of string). 
Corresponding units to the basic data found in c.data (ex. ["g/m3","seconds",...]). 
### c.orient (string). 
Orientation of the main data. Populated upon initialization. SAMAC has only been tested with the 'row' orientation. If the data is oriented in columns, c.orient='col'. In the case methods fail, it may be quicker to transpose c.data than modifying methods. Both are possible. 
### c.extradatanum (integer). 
Number of times the methods add2basic was used to add data with a different time stamp from the basic data in c.data after initialization. 
### c.extradata (list of 2d numpy arrays or masked arrays). 
Extra time series data with a different time stamp from the basic data. The format is the same as for the basic data, and there also must be a time stamp row in the data set. Each data set (a 2d numpy array) is an item of the list. 
### c.extrattl (list of 1d lists of strings). 
List of the corresponding titles or descriptions of the data found in c.extradata (ex. \['time','lwc',...\]). The list's position in the general list must correpond to the position of the data set in the extradata list. 
### c.extraunit (list of 1D lists of strings). 
List of the corresponding units of the data found in c.extradata (ex. \['days','g/m3',...\]). The list's position in the general list must correpond to the position of the data set in the extradata list and extrattl list. 
### c.sd (List of dictionaries). 
Size distribution section. Each instrument measuring a size distribution gets a position in the list. All size distributions are stored in this section. Each individual size distribution can be accessed using c.sd\[n\] where n is a number representing the position of a distribution in the list (integers from 0 to the number of size distributions -1). 
    If there is a size distribution instrument but no measurements were made during the cloud measurements, the size distributions can be initialized with nan or empty arrays. Note that when using the method 'filler' if nans are used, nans are returned; if empty arrays are used, zero concentrations are returned. 
#### c.sd\[n\] (dictionary).
Size distribution unit including concentration data, size bins, time stamps, distribution name, units, mean and median diameter, total concentration, source file and size distribution type.    
#### c.sd\[n\]\[“data”\]  (2d numpy array).
Size distribution concentration as a function of time and size (size bins as rows and time as columns). The concentration must be in dN/dlogDp format for methods to work properly on it. Method to convert size distributions into dN/dlogDp and back are available in CloudDataSorter.py.   
#### c.sd\[n\]\[“bins”\] (1d numpy array).   
Mean particle diameter sizes (1 per bin) of the distribution. The array should be as long as the number of rows in c.sd\[n\]\[“data”\].   
#### c.sd\[n\]\[“time”\] (1d numpy array).  
Times at which the size distribution was recorded. The array should be as long as the number of columns in c.sd\[n\]\[“data”\].   
#### c.sd\[n\]\[“Distname”\] (string).   
Name of the size distribution, either an instrument name or a more descriptive name, to the user's discretion.   
#### c.sd\[n\]\[“units”\] (string).  
Units of the size distribution's concentration.    
#### c.sd\[n\]\[“medp”\] (1d numpy array).  
Median particle diameter for this size distribution. The array should be as long as the number of columns in c.sd\[n\]\[“data”\].     
#### c.sd\[n\]\[“mdp”\] (1d numpy array). 
Mean particle diameter for this size distribution. The array should be as long as the number of columns in c.sd\[n\]\[“data”\].   
#### c.sd\[n\]\[“total”\] (1d numpy array).   
Total particle number concentration for this size distribution. The array should be as long as the number of columns in c.sd\[n\]\[“data”\].    
#### c.sd\[n\]\[“sourcefile”\] (string).   
Source file for the size distribution's data.   
#### c.sd\[n\]\[“sdtype”\] (string).   
Type of particles measured in this size distribution (Aerosol, Cloud droplet, or Precipitation). SAMAC supports, A,C and P, followed by a 1 to denote priority of an instrument (for example A1 for the primary aerosol size distribution). Users can improvise around it, but should be careful and verify how the methods behave with their new system.   

### c.times (dictionary)   
Manoeuvre times - Times at which the cloud measurement and manoeuvres start and end. All times in the structure should be in days since 1 January of year 1 (1 Jan of year 1 at noon would be written 1.5). This can be calculated using the python datetime module and method "toordinal". The dictionary contains the overall cloud times, and times for manoeuvres above cloud, below cloud, horizontally in-cloud and vertically through clouds.   
#### c.times\[“cloud”\] (2d numpy array 1X2)
Times at which the measurements of the cloud started and ended. Start time at \[0,0\] and end time at \[0,1\] (they would be reached by typing c.times\[“cloud”\]\[0,0\] and c.times\[“cloud”\]\[0,1\] respectively).    
#### c.times\[“abovecloud”\] (2d numpy array NX2) 
Times at which the measurements above the cloud started and ended. Shape is N per 2. Start time at \[N,0\] and end time at \[N,1\] where N is the (N-1)th measurement leg or scan number above cloud.   
#### c.times\[“belowcloud”\] (2d numpy array NX2) 
Times at which the measurements below the cloud started and ended. Shape is N per 2. Start time at \[N,0\] and end time at \[N,1\] where N is the (N-1)th measurement leg or scan number below cloud.   
#### c.times\[“horicloud”\] (2d numpy array NX2) 
Times at which the measurements horizontally in the cloud started and ended. Shape is N per 2. Start time at \[N,0\] and end time at \[N,1\] where N is the (N-1)th measurement leg or scan number horizontally in cloud.    
#### c.times\[“verticloud”\] (2d numpy array NX2) 
Times at which the measurements vertically in the cloud started and ended. Shape is N per 2. Start time at \[N,0\] and end time at \[N,1\] where N is the (N-1)th measurement leg or scan number vertically in cloud.    
### c.descedit (integer) 
Number of times the method 'describe' has been used to either create or edit the Descriptive Data section (used to know whether to go through the basic description or allow editing).   
### c.desc (dictionary). 
Section where qualitative or descriptive data is stored. Can be filled or edited using method 'describe', or using this kind of line: c.describe\["newentry"\]='newentryvalue'    
####  c.desc\[“campaign”\] (string) 
Name of the campaign or project where the data was measured or created.    
#### c.desc\[“date”\] (string). 
Date on which the cloud was measured, YYYYMMDD   
#### c.desc\[“time”\] (string). 
The time at which the cloud measurement started, HH:MM    
#### c.desc\[“cloudtype”\] (string). 
Type of cloud observed (e.g. Stratiform, convective, etc.)    
#### c.desc\[“environment”\] (string). 
Environment in which the cloud was situated (e.g. Maritime, desert, tropical forest, etc.)    
#### c.desc\[“flight#”\] (string). 
Flight or simulation number or name   
#### c.desc\[“humanplace”\] (string). 
Place above which the cloud was measured. The place should be recognizable by humans (e.g. a city name)   
#### c.desc\[“warmcold”\] (string). 
Warm, cold (ice), or mixed clouds    
#### c.desc\[“landwater”\] (string). 
Surface type below the cloud: land, water or both.    
#### c.desc\[“layered”\] (string). 
Describes if there is a knowledge of other layers of cloud above or below the measured cloud     
!! These are only suggested descriptives and more can be added. The keywords used as entries should be consistent for users to be able to use the full potential of this section. !!   

### c.props (dictionary). 
Section in which properties needing human input are stored after initialization. New properties can be added at will by adding a key to the dictionary: c.props\["newproperty"\]='newpropertyvalue'. The properties in the dictionary can be of any type e.g. string, array, list. 
#### c.props\[“height”\] (list of numpy arrays). 
Base and cloud top height for all vertical profiles (lower and upper estimates). Generate this entry using method 'defheight'. For each vertical profile there is a height entry (in the same order). Each entry is an array of shape 4 by 1 that includes the lowest and highest estimate for cloud base and lowest and highest estimate for cloud top.    
#### c.props\["BGheight"\] (list of numpy arrays). 
Base and cloud top height for all vertical profiles (best guess). Generate this entry using method 'defBGheight'.For each vertical profile there is a best guess height entry (in the same order). Each entry is an array of shape 2 by 1 with the best guess for cloud base and cloud top.   
#### c.props\[“lwcflags”\] (list of numpy arrays). 
Flags reflecting the quality of the LWC profile compared to the adiabatic LWC. Generate this entry using method 'lwcflag'. For each vertical profile there is a LWC profile quality entry (in the same order). Each entry is an array containing all the flags pertinent to the profile.    

# Essential titles for SAMAC to work    
Some titles in c.dttl and c.extrattl must conform to a predefined naming for some of the methods to work properly. Here is a list of predefined titles that must be used for the primary measurements of the types below:    
*Data measured*      |     *predefined name*     |    *note*   
---------------------|---------------------------|------------------    
time stamps      |     time                |    must be in ordinal format (number of days since jan 1 of year 1)    
- altitude              altitude                meters are the recommended units 
- latitude              latitude                keep the sign according to international standards 
- longitude             longitude               keep the sign according to international standards 
- theta D               theta-d 
- theta Q               theta-q 
- theta E               theta-e 
- temperature           temperature 
- relative humidity     RH                      Python is a case-sensitive language 
- pressure              Pressure 
- liquid water content  LWC 
- wind speed            windspeed 
- wind direction        winddir 
- updraft velocity      udvel 
- true air speed        *TAS*                   must have the sequence TAS in its name 
