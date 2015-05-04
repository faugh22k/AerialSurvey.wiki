_please refer to the requirements document_

##Navigation Manager 
* Display Ground Speed and other GPS data
* Make buttons larger
* Display GIS map data underneath lines and points
* Fix flickering breadcrumb display
* Improve rotation of the canvas such that the direction of movement is always towards top of the screen.
   * (currently, the rotation is a little jumpy)
* Handle GPS errors, such as bluetooth disconnect, without crashing
   * goal behavior: if GPS disconnects or fails to send valid data, application should pause at the current state, and try to reconnect with the GPS and/or read data until it is valid (depending upon the situation)

##Pre-flight Mode
* Fill screen
* Fix alignment and formatting of components

##Additional Functionality
* Wrap application as an executable (.exe) 
* Enable exporting of flown flights as shapefiles
* Add a prompt before exit:
   * prevent accidental exit 
   * ask whether the flight should be exported
