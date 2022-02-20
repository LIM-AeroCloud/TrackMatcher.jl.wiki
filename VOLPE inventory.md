# [Home](Home) / [Manual](Manual) / [Input Data](Input-Data) / VOLPE inventory

Volpe AEDT fuel consumption and emissions inventory
---------------------------------------------------

The VOLPE AEDT Fuel Consumption and Emissions Inventory is stored in comma-separated
`csv` files. All flights __starting__ at one day are stored in the same file named:

```
<m>_<d>_<y>_SEGMENT.csv

<m> ... 1- or 2-digit number of the month
<d> ... 1- or 2-digit number of the day
<y> ... 4-digit number of the year
```

For the programme to perform correctly, please leave the file structure, especially
the column names, unchanged.

Each database file consists of 30 columns as specified in the table below.  
The first 2 rows in each data files contain header information with column names,
the last 2 rows hold information about the database size. These rows are skipped
as they are not needed for the data processing.


Col. # | Column name | Data type | Description
------:|:------------|:----------|:-----------
  1 | FLIGHT_ID | Int | unique flight/database identifier
  2 | SEGMENT_NO | Int | Segment number for current record
  3 | LATITUDE | Float | Latitude in degrees at the start of segment
  4 | LONGITUDE | Float | Longitude in degrees at the start of segment
  5 | ALTITUDE | Float | Altitude Above Mean Sea Level at the start of segment
  6 | SEGMENT_MONTH | Int | Month at the start of segment
  7 | SEGMENT_DAY | Int | Day at the start of segment
  8 | SEGMENT_YEAR | Int | Year at the start of segment
  9 | SEGMENT_HOUR | Int | Hour at the start of segment
 10 | SEGMENT_MIN | Int | Minute at the start of segment
 11 | SEGMENT_SEC | Int | Second at the start of segment
 12 | EMISSIONS_MODE | Int
 13 | TEMPERATURE | Float | Temperature in Fahrenheit at start of segment
 14 | PRESSURE | Float | Air pressure in inches of mercury at start of segment
 15 | HUMIDITY | Float | Percentage of Humidity at start of segment
 16 | SPEED | Float | Speed in knots at the start of segment
 17 | SEGMENT_TIME | DateTime | Duration of the current segment; `dateformat="mm/dd/yyyy HH:MM:SS.sssm"`\*
 18 | TRACK_DISTANCE | Float | Ground Distance of current segment
 19 | THRUST | Float | Thrust in pound force at the start of segment
 20 | WEIGHT | Float | Weight in kilograms at the start of segment
 21 | FUELBURN | Float | Fuel consumption in kilograms
 22 | CO | Float | Grams of carbon monoxide produced in segment
 23 | HC | Float | Grams of hydrocarbons produced in segment
 24 | NOX | Float | Grams of hydrocarbons nitrogen oxides in segment
 25 | PMNV | Float | Grams of non-volatile particulate matter produced in segment
 26 | PMSO | Float | Grams of volatile sulfur particulate matter produced in segment
 27 | PMFO | Float | Grams of volatile fuel organics particulate matter produced in segment
 28 | CO2 | Float | Grams of carbon dioxide produced in segment
 29 | H2O | Float | Grams of water produced in segment
 30 | SOX | Float | Grams of sulfur oxides produced in segment

\*m is a workaround that allows reading in microseconds; although it is not the
correct format identifier for microseconds, Julia reads the formatted string without error.



###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Input Data](Input-Data) | [🔝 back to top](VOLPE-Inventory)  
[⏪ Overview](Overview) | [◀ Type Tree](Type-Tree) | [▶ FlightAware archive](FlightAware-archive) | [⏩ Software Details](Software-Details-and-Adjustments)
