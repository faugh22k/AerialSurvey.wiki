(license to add: gpl v3, provided that it's compatible with the libraries we're using)

## Add Preflight Mode

* Mode is needed to set colors, gis files, and line weights. 
* Add main application code to switch from preflight mode to navigation mode

**Goal:** complete by Tuesday April 22nd   

**Kim** 

## Restructure and Reorganize Transformations 
 
* When incorporating the Transformation code into the rest of the application code, we discovered that it was structured in a way that required a the caller to keep track of more things than would be best (from maintainability standpoint). We're making a couple changes to the structure of the calculations of the display coordinates (gotten in relation to original lat,long, and the current scale, transform, and rotate of the canvas from a center point). 

**Goal:** complete by Tuesday April 21nd   

**Elizabeth**

## Draw Breadcrumbs
_question: Elizabeth, merge with the initial progress reported in completed activities? We don't have it with real data yet, but we have the back-end, no? Either way is fine--just jotting this down so we don't forget._

* auto center and rotate about the center point (provided by the gps)
* Write the back-end and front-end necessary to support drawing breadcrumbs. For testing, work from a file with sample GPS data. Draw the breadcrumbs for the data in the file. 
   * change breadcrumbs from dots to dash 
   * scale line weights by scaling


**Goal** Complete by Monday, March 31  

**Elizabeth**




====================== 
======================
(contains in-progress activities. The activities here should identify the finer-grained tasks involved in the activity, who each is assigned to and when, and progress that we are making on the tasks)