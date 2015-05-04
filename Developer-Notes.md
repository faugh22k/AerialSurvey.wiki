##Reading GPS Data
* This code depends on GPS Gate 
   * users need to configure GPS Gate to pair with the GPS before launching application
   * GPS Gate also needs to be turned on prior to launching application
* This code reads the GPS data stream in NMEA format (industry standard)
   * Either the GPS library needs to output the data in NMEA format
   * Or, the data stream needs to be converted to NMEA format by another library before being read by the code


##Processing GPS Data
* The GPS gives data faster than the application can process it.
   * Therefore, the data needs to be read once every n milliseconds
   * this frequency should be determined by the rate the GPS obtains data from satellites.
   * Garmin GPS (used during the semester) obtains new data once every second.


##Backend
* Mathematical calculation methods written from scratch
   * no libraries apart from Python built-in Math module are used
   * these methods are in point.py and line.py