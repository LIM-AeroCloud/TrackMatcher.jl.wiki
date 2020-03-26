# [Home](Home) / [Manual](Manual)

Database overview
-----------------

All data from the different databases are read from the input files and stored in
Julia structs with a unified format as depicted in the schematic below.

![Database structure](FIG/DB.jpg)

Filled circles of fields in structs of the above schematic indicate that these
fields are mandatory. They are needed to compute the intersections between flight
and satellite trajectories.

The database structs can be instantiated by handing over the data to every field.
Simple checks will be ensured that the data is correct. However, convenience constructors
exists to exist loading the data as explained in the following sections:

- [Flight database](FlightDB)
- [Satellite database](SatDB)


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [🔝 back to top](Data-Processing)  
[⏪ Overview](Overview) | [◀ CALIPSO data](CALIPSO-Data) | [▶ FlightDB](FlightDB) | [⏩ Software Details](Software-Details-and-Adjustments)
