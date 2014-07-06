**SAMAC**: Software for Airborne Measurements of Aerosol and Clouds 

SAMAC was created between 2011 and 2014 to facilitate processing a large number of aircraft-measured clouds and compare them with each other. It is written in Python.


***
**Copyright 2014 Stephanie Gagne, Landan MacDonald**

This file is part of SAMAC.                                               

SAMAC is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.                                       

SAMAC is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.                              

You should have received a copy of the GNU General Public License along with SAMAC.  If not, see <http://www.gnu.org/licenses/>. 
***
          
# Introduction
SAMAC is a pre-defined structure, fit to host airborne cloud measurements and a set of methods to help analyzing the data, and compare clouds with each other. SAMAC is entirely writen with Python. Python is a free open-source programming language that can be used on any major Operating System. SAMAC is open source and users are encouraged to write new methods and pieces of code, and make improvements to the code. 


# Before using SAMAC 
* Download the suite of code files at https://github.com/StephGagne/SAMAC using the "download zip" button and save them in the directory of your choice. 
* If not already installed, install Python [here](http://www.python.org/download/). Linux users can install using the Synaptic Software Manager. 
* The use of IPython is recommended and the software has only been tested under IPython. It can be downloaded [here](http://ipython.org/)
* Some more Python modules must also be installed.       
    Note that one can also use [Enthought Canopy](https://www.enthought.com/downloads/) to manage the Python packages. 
    * [Scipy and NumPy](http://www.scipy.org/install.html)
    * [Matplotlib](http://matplotlib.org/users/installing.html) 
    * [Basemap](http://matplotlib.org/basemap/users/installing.html)
    * [h5py](http://www.h5py.org/)   
    * xlrd
* SAMAC cannot be used without a populated cloud object. To know how to create a cloud object, read [How to create a SAMAC cloud](https://github.com/StephGagne/SAMAC/wiki/How-to-create-a-SAMAC-cloud) and [SAMAC structure](https://github.com/StephGagne/SAMAC/wiki/SAMAC-cloud-structure). An example cloud object ExampleCloud.p can be downloaded with this package and loaded using the following commands: 
    * `import pickle`
    * `ExCloud=pickle.load(open("/PATH/ExampleCloud.p","rb"))`
    
# Running SAMAC
* Open an IPython shell in the same directory the suite of code files has been downloaded to. 
* Note that although IPython runs in the directory of the software program, the data itself does not need to be in this directory. 
* Load the example cloud using pickle, or some of your own saved cloud instances. 
    * `import pickle; `
    * `ExCloud=pickle.load(open("/PATH/ExampleCloud.p","rb"))`
* To call on a method on cloud 'ExCloud', type ExCloud.METHODNAME(options). The final parentheses, even if empty, must be present after the method name, e.g. ExCloud.overview(). 
* To view the description of a method and its options, type help(ExCloud.METHODNAME). Type 'q' to quit the help mode and return to the IPython shell. 
* To call on a property on cloud 'ExCloud', type ExCloud.PROPERTYNAME. There are no parentheses after properties. Properties return answers (as do some methods) and it is sometimes useful to have this answer stored in a variable rather than to have it appear on the IPython shell. To store the answer in a variable called 'AnswerVariable', type AnswerVariable=ExCloud.PROPERTYNAME. 
* A list and description of the methods and properties available, visit [SAMAC methods and properties](https://github.com/StephGagne/SAMAC/wiki/SAMAC-Methods-and-Properties)

# How to help improving SAMAC
You can report bugs using the [Issues](https://github.com/StephGagne/SAMAC/issues) section (circled exclamation mark on the right hand menu) and open an issue. The same section can be used to suggest improvements, new methods, and so on. 
To actively contribute to the project (code new methods, modify existing ones, etc.), [fork](https://help.github.com/articles/fork-a-repo) the repository and make your changes. Once your changes are made and tested, you may send a pull request to have your code merged with the original/main branch of SAMAC for the benefit of all users. 