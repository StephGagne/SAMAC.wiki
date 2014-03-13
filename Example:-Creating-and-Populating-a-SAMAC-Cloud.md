This page offers an example as to how to create a cloud object from data files. The data files from which the SAMAC cloud is created in this example correspond to the data found in the example cloud object ExampleCloud.p. Note that the data provided is not real measurement data and may not represent a consistant cloud behaviour.     
The data files provided in the package are:
* BasicAircraftData.dat: Basic aircraft data and other measurements
* AerosolMeasurer.dat: Aerosol size distribution
* RainMeasurer.dat: Hydrometeor size distribution
* CDMeasurer: Cloud droplet size distribution
* ExtraData_ThetaQ.dat: Theta-Q data, on a different time stamp as the basic aircraft data

First, the user must import their data into python, and create a cloud instance. The code below is an example that works with the files provided. Every user will have different file format and should find the best way to import their own data.     
<pre><code>import numpy as np 
import csv</pre></code>
Now we must open the Basic Aircraft Data file and store its data in Python.     
<pre><code>f=open('BasicAircraftData.dat','r') 
lines=f.readlines()
f.close()</pre></code>
The end-of-line marks must be removed:    
<pre><code>for i in range(len(lines)):
    lines[i]=lines[i].strip()</pre></code>     
In BasicAircraftData.dat, the titles and units occupy the first and second lines. We can get the titles and units like this:
<pre><code>titles=list(map(str,lines[0].split(',')))
units=list(map(str,lines[1].split(',')))</pre></code>   
Here, we use the split tool to split when the comma is encountered. Then we use the map tool to write the entries as strings in a list.    
We need to take the data (the numbers) and format it as a numpy masked array.
<pre><code>df=list()
for l in lines[2:]:        # the data starts on the 3rd line, in Python, that is from line 2 (0,1,2).
    df.append(map(float,l.strip().split(',')))
data=np.ma.array(df)    # formatting the data as a masked array</pre></code>    
We could have also used [numpy.loadtxt](http://docs.scipy.org/doc/numpy/reference/generated/numpy.loadtxt.html) as `df=np.loadtxt('BasicAircraftData.dat',skiprows=2,delimiter=',')`, which will load the data as floats into a numpy array, skip 2 rows of header, and use commas as delimiters. This function saves the trouble of using map, strip and split.   
  
Now we will create an empty Times of Manoeuvres box as a dictionary.
<pre><code>times={
"abovecloud": np.zeros((0,2)),
"belowcloud": np.zeros((0,2)),
"cloud": np.zeros((0,2)),
"horicloud": np.zeros((0,2)),
"verticloud": np.zeros((0,2))
}</pre></code>
We create an empty Size Distribution box
<pre><code>sizedist=list()</pre></code>
We are now ready to create a cloud object (we have all the data needed).
<pre><code>import Cloud
c=Cloud.Cloud(data.transpose(),titles,units,times,sizedist)</pre></code>
Your SAMAC cloud object is now created!     
We can now use built-in methods to complete the SAMAC cloud object.     
The user can define the Times of Manoeuvres using `c.timechange()`     
Make sure to define the start and end times of the cloud object before using other methods as it might make some methods crash. This can also be done by copying the first and last time in c.data:    
<pre><code>c.times["cloud"]=np.array([[c.data[0][0], c.data[0][-1]]])    # assuming the time is found in the zeroth position</pre></code>
The user can add the size distributions using `c.addsizedist()`. Follow the instructions on the screen. If a column isn't available, just press enter.     
The user can add Theta-Q data using `c.add2basic()`. Similarly to the basic aircraft data, the new data needs to be loaded into python before it is transferred to the cloud object. 
<pre><code> # Opening the file
f=open('ExtraData_ThetaQ.dat','r')
lines=f.readlines()
f.close()
 # stripping from end-of-line marks
for i in range(len(lines)):
    lines[i]=lines[i].strip()
 # getting titles and units
titles=list(map(str,lines[0].split(',')))
units=list(map(str,lines[1].split(',')))
 # getting and preparing data in numpy array format
df=list()
for l in lines[2:]:
    df.append(map(float,l.strip().split(',')))
xdata=np.ma.array(df)</pre></code>
Once the data is loaded into Python, the method add2basic can be called, passing the data as inputs:
<pre><code>c.add2basic(xdata,titles,units)</pre></code>
The user must define Descriptive Data using `c.describe()`. Some methods won't work without it.    
It is always a good idea to save the created clouds to access them and continue developing them later. Using pickle is a good way to save objects, insuring that the structure stays the same.
<pre><code>import pickle
pickle.dump(c,open("mycloud.p","wb"))</pre></code>

***

Return [Home](https://github.com/StephGagne/SAMAC/wiki)
