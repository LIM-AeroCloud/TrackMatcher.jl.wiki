# [Home](Home) / [Manual](Manual) / [Input Data](Input-Data) / FlightAware web data

Web content
-----------

### Motivation

As databases with tracked flight data are expensive, a third option is included
in _TrackMatcher_, where input data can be obtained from the
[FlightAware website](https://flightaware.com). However, as web formats may change
frequently over the time, it cannot be guaranteed that this option will work
flawlessly and might need some adaption of the source code.

The intention of this third database method is that tracking data from the
[FlightAware website](https://flightaware.com) are directly copied to a text file
and saved with the `.dat` or `.txt` file extension. By doing so, data should be
stored as a tab-separated table with the columns as given below.


### Data Format

FlightAware online data are stored in `.dat` or `.txt` text files with 10
tab-separated columns as givin in the below table. The following naming convention
is used for all online data files:

```
<flight ID>_<dd>-<mmm>-<yyyy>_<ORIG>-<DEST>.[txt/dat]

<flight ID> ... Flight designator
<dd> .......... 2-digit day
<mmm> ......... abbreviated month name in English
<yyyy> ........ 4-digit year
<ORIG> ........ ICAO airport code of origin
<DEST> ........ ICAO airport code of destination
[dat/txt] ..... optional file extensions
```

__Important information is obtained from the file name, which, consequently, must not be changed.__ 
Changing the file format, column or file names may result in unintentional behaviour 
or even failure of the programme.

Col. # | Column name | Data type | Description
------:|:------------|:----------|:-----------
  1 | Time (<time zone>) | Time; `dateformat=""I:M:S p""`\*
  2 | Latitude | Float | Latitude in degrees of current segment
  3 | Longitude | Float | Longitude in degrees of current segment
  4 | Course | Int | Heading of aircraft in degrees of current segment
  5 | kts | Float | Groundspeed in knots of current segment
  6 | mph | Int | Groundspeed in miles per hour of current segment
  7 | feet | Float64 | Altitude in feet of current segment
  8 | Rate | Int | Climbing rate in <span style="color:red">feet/min</span> of current segment
 10 | Reporting Facility | String | Name of reporting facility

\*12-hour time format will only work for Julia version 1.3 or higher;
for lower versions, time is calculated manually from the input string.


### Further input formats

Different column delimiters can be used for the input text files, which will be automatically
recognised by the file reading routine for many delimter characters. If your delimiter is
not recognised, use the keyword argument `odelim`, when loading `FlightDB` to specify
a `Char` or `String` as delimiter.

__If your browser removes trailing whitespace upon saving, automatic delimiter recognition will fail.__
Use the `odelim` kwarg in `FlightDB` to explicitly define tabs as delimiters, e.g. with:

```julia
FlightDB("o", "data/online", odelim = '\t')
```


If the web contents have been saved to Microsoft Excel files, a
[Julia package](https://github.com/pb866/xls2txt.git) with a  conversion tool
to read the Excel files and save the contents to text files exist. All input files
must be pre-processed with this package before they can be used for _TrackMatcher_.  

__However, it is not recommended to save data to Microsoft Excel files as the file
format may vary depending on your locale (regional and language settings).__  

The [xls2txt package](https://github.com/pb866/xls2txt.git) has an option to convert
numbers using comma as a decimal separator to a number format with decimal points.
However, the programme is still experimental and converted files should be carefully
checked.



###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Input Data](Input-Data) | [🔝 back to top](FlightAware-web-data)  
[⏪ Overview](Overview) | [◀ FlightAware archive](FlightAware-archive) |  [▶ Cloud-Track Data](Cloud-Track-Data) | [⏩ Software Details](Software-Details-and-Adjustments)
