##Reading GPS Data
* This code depends on GPS Gate 
   * users need to configure GPS Gate to pair with the GPS before launching application
   * GPS Gate also needs to be turned on prior to launching application
      * When GPSGate installs, it is automatically configured to start upon device start
   * GPSGate provides time and data filtering, translation from garmin to NMEA, and setting of port numbers. 
* This code reads the GPS data stream in NMEA format (industry standard)
   * Either the GPS library needs to output the data in NMEA format
   * Or, the data stream needs to be converted to NMEA format by another library/GPSGate before being read by the code


##Processing GPS Data
* The GPS gives data faster than the application can process it.
   * skip to the last line when reading in data
   * use time filter in GPSGate so that data is sent at a maximum rate
      * even when getting the last line, data comes in too fast without the filter


##Backend
* Mathematical calculation methods written from scratch
   * no libraries apart from Python built-in Math module are used
   * these methods are in point.py and line.py