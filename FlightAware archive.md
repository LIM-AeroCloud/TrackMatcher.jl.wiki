# [Home](Home) / [Manual](Manual) / [Input Data](Input-Data) / FlightAware archive

FlightAware archived data
-------------------------

The FlightAware archive is stored in comma-separated `csv` files.
Each database file consists of 16 columns as specified in the table below.  
For the programme to perform correctly, please leave the file structure, especially
the column names, unchanged.


Col. # | Column name | Data type | Description
------:|:------------|:----------|:-----------
  1 | FLight ID | String | unique database ID
  2 | Ident | String | flight identifier
  3 | Origin | String | ICAO airport code of origin
  4 | Destination | String | ICAO airport code of destination
  5 | Aircraft Type | String | String identifying the aircraft type
  6 | Time (UTC) | DateTime | date and time of current segment; `dateformat="m/d/y H:M:S"`
  7 | Latitude | Float | Latitude in degrees of current segment
  8 | Longitude | Float | Longitude in degrees of current segment
  9 | Groundspeed (knots) | Int | Groundspeed in knots of current segment
 10 | Altitude (feet) | Int | Altitude in feet of current segment
 11 | Rate | Int | Climbing rate in feet/min of current segment
 12 | Course | Int | Heading of aircraft in degrees of current segment
 13 | Direction | String | Heading of aircraft expressed as direction in current segment
 14 | Facility Name | String | Reporting facility name
 15 | Facility Description | String | Reporting facility description
 16 | Estimated | String | Flag for estimated values (`"yes"`/`"no"`)

Slightly different versions of the input files exist for different years with deviations in the
column names and order. _TrackMatcher_ is able to acount for two different versions of the input files. 


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Input Data](Input-Data) | [🔝 back to top](FlightAware-archive)  
[⏪ Overview](Overview) | [◀ VOLPE inventory](VOLPE-inventory) | [▶ FlightAware web data](FlightAware-web-data) | [⏩ Software Details](Software-Details-and-Adjustments)
