# [Home](Home) / [Manual](Manual) / Data Processing

Database overview
-----------------

This section explains the data handling and storage in _TrackMatcher_.
All data from the different databases are read from the input files and stored in
Julia structs with a unified format.

The following subsections explain data processing of the

- [Flight database](FlightSet)
- [Cloud database](CloudSet)
- [Satellite database](SatSet)
- [Intersection data](Intersection-Data)

In each subsection, schematics of the Julia structs for each data type are provided
with the fields and data types indicated. Field names are listed with a filled circle,
if data of that field are necessary for the processing in _TrackMatcher_. Optional data
are marked by open circles.

###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [🔝 back to top](Data-Processing)  
[⏪ Overview](Overview) | [◀ CALIPSO data](CALIPSO-Data) | [▶ FlightSet](FlightSet) | [⏩ Software Details](Software-Details-and-Adjustments)
