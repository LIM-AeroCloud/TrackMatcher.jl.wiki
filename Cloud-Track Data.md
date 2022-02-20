# [Home](Home) / [Manual](Manual) / [Input Data](Input-Data) / Cloud-Track Data

Cloud-Track data
----------------

Cloud-Track data by 
[Seelig et al.(2021)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2021JD035577)
are provided as `mat` files. These file include a top layer struct named `cloud`. The constructor
for loading cloud-track data can adjust for different top layer struct names with the keyword
argument `structname`. The `cloud` struct includes the fields `timestamp` and `centrLonLat` from
which the `time`, `lat`, and `lon` are read.

Cloud-track data is still experimental in _TrackMatcher_ and no further observational data are
retrieved from the input files.



###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Input Data](Input-Data) | [🔝 back to top](Cloud-Track-Data)  
[⏪ Overview](Overview) | [◀ FlightAware web data](FlightAware-web-data) |  [▶ CALIPSO data](CALIPSO-Data) | [⏩ Software Details](Software-Details-and-Adjustments)
