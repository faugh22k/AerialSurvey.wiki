## Completed Commenting Code in Created Files
_completed Sunday, May 3rd_

Completed documentation commenting in files we created.  
* aerialSurveyApplication.py
* breadcrumbs.py
* flightPlan.py
* gpsReader.py
* line.py
* navigationManager.py
* point.py
* preflightMode.py
* shapefile.py


## Breadcrumbs Functionality
_completed Friday, May 1st_

Added ability to clear the display of breadcrumbs. The points themselves remain stored since they should be included in any file export. 

Stabilized display of breadcrumbs so that the same breadcrumb points will display (we only draw them at a certain frequency, because otherwise we would have a very crowded display). Before, different breadcrumbs would display at each refresh, creating a disorienting shifting display. 

 
## Full GPS Incorporation; Working Refresh Runtime Structure
_completed Friday, May 1st_

Fully incorporated GPS:
   * read latitude, longitude, bearing, and ground speed
   * Skip to the most recently sent data, since it is given faster than we can process it
      * Reading until running out of data does not work by itself, since the GPS data is given so fast; also use a time filter in GPSGate to cut back on the rate at which data is given.

Runtime Structure:
   * Use a delayed recursive call in order to continually perform data retrieval and display updates
      * Without a recursive call (such as an infinite loop) the display never actually repaints until the application stops running, due to the way Python handles threading

 
## Drew Plane
_completed Thursday, April 30th_

Drew an isosceles triangle representing the plane, with the tip pointing in the direction indicated by the bearing read from the GPS.


## Restructure and Reorganize Transformations 

_completed Wednesday, April 29th_

* When incorporating the Transformation code into the rest of the application code, we discovered that it was structured in a way that required a the caller to keep track of more things than would be best (from maintainability standpoint). We're making a couple changes to the structure of the calculations of the display coordinates (gotten in relation to original lat,long, and the current scale, transform, and rotate of the canvas from a center point).  

**Elizabeth**


## Add Preflight Mode

_completed Tuesday, April 22nd_

* Mode is needed to set colors, gis files, and line weights. 
* Add main application code to switch from preflight mode to navigation mode 

**Kim** 


## Incorporate GPS Code
_completed Monday, April 13th_

Incorporated gps code into new Application code.


## Create Main Application Code 
_completed Monday, April 13th_

Restructured the existed code into a structure more geared toward using as part of an Application. Created a class that runs the Navigation mode of the Application, and creates a window that contains buttons and a canvas


## Read GPS Data
_completed Wednesday, April 1st_
* Get GPS Data from GPS Gate output [(about GPS Gate)](https://github.com/faugh22k/AerialSurvey/wiki/Completed-Activities#setup-gps-gate)
* Parse the received NMEA data. (only GPGGA sentences) 
   * Get valid Latitude and Longitude, converted into decimal format rather than minutes and seconds


## Draw Breadcrumbs

_completed Monday, March 31st_

* auto center and rotate about the center point (provided by the gps)
* Write the back-end and front-end necessary to support drawing breadcrumbs. For testing, work from a file with sample GPS data. Draw the breadcrumbs for the data in the file. 
   * change breadcrumbs from dots to dash 
   * scale line weights by scaling

**Elizabeth**


## Draw Ramps; Draw initial Breadcrumbs
_completed Friday, March 27th_

* Read in ramp data and display differently than flight lines
* Draw Breadcrumbs using fake data while waiting for current GPS Data

## Setup GPS Gate
_completed: during Spring Break_

[GPS Gate Website](http://gpsgate.com/products/gpsgate_client)
   * [User Guide](http://gpsgate.com/support/client_users_guide)

GPS Gate is a program that takes GPS input and sends it out in a number of ways. Its main purpose is to allow multiple programs to access the GPS at once: they connect to different virtual ports created by GPS Gate since only one program can connect to a port at once. GPS Gate provides support for Garmin GPSs: it converts from the Garmin Binary Data to NMEA, which it sends to the virtual ports. 

## Translate, Rotate, Scale
_completed: during Spring Break_

Calculate transformed coordinates for Rotate, Scale, and Transform
   * (scale and rotate both occur around a specified point)

Successfully display GIS Flight Lines at a reasonable scale, and rotate around a made-up GPS location
   * (rotation will occur around the current GPS location)

## Setup Surface Pro 2
_completed: Thursday, March 5th_

Programs Installed:  
* Development-Related
   * Python 2.7.9
   * GitHub (includes Git and Git Shell)
   * Sublime Text 2.0.2
   * Visual Studio 2013 (Free Version)
* Security
   * McAfee VirusScan Enterprise (The School's)
   * Spybot - Search & Destroy (Free Version)

## Fix Asus Eee PC
_completed: Sunday, March 1st_

* Windows 7 Home Premium successfully installed.  
* Programs Installed:
   * Development-Related
      * Python 2.7.9
      * GitHub (includes Git and Git Shell for command-line commands)
      * Sublime Text 2.0.2
      * Visual Studio 2013 (Free Version)
   * Security
      * McAfee VirusScan Enterprise (The School's)
      * Spybot - Search & Destroy (Free Version)
   * Others
      * Google Chrome (includes Adobe Flash Player, apparently)
      * Adobe Reader XI
      * Java 8 SE Runtime Environment

## Connect to GPS
_completed: Wednesday, February 25th_

* Established connection using pyserial and pynmea
* Read preliminary data from GPS

## Read GIS
_completed: Thursday, February 19th_

* Read the shapes from GIS shp file
   * Get the x,y coordinates for each shape
   * library: pyshp

## Choose Libraries   
_completed: Tuesday, February 17th_

1. GIS: pyshp
   * [github repository](https://github.com/GeospatialPython/pyshp) 
   * [wiki](https://code.google.com/p/pyshp/w/list)
   * [shapefile technical specification](http://www.esri.com/library/whitepapers/pdfs/shapefile.pdf)
   * [example](https://code.google.com/p/pyshp/wiki/PyShpDocs)
2. GPS: gpsd
   * [post about project with gpsd](http://blog.perrygeo.net/2007/05/27/python-gpsd-bindings/)
   * [simple example](http://blog.perrygeo.net/2007/05/27/python-gpsd-bindings/)




 
================== 
================== 
(document the completed activities. When an activity is complete, move its documentation from the in-progress page to the completed page. Note the date when the activity was completed) 