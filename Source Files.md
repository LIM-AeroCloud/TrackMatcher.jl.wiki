# [Home](Home) / [Software Details and Adjustments](Software-Details-and-Adjustments) / Source Files

Source Files
------------

### Overview of source files

Code in _TrackMatcher_ is structured as given in the table below. Further help for individual
functions can be obtained from the docstrings. Docstrings can be accessed through the help menu in
Julia by typing `? <function name>` in the REPL.

Source file | purpose | routines
------------|:--------|:--------
clouddata.jl | loading cloud-track data | loadCloudTracks, readMAT, storeMAT!
conversions.jl | type, format, and unit conversions | Float16, Float32, Float64, convertFloats!, convertUTC, earthradius, ft2m, ftpmin2mps, knot2mps
datachecks.jl | system scans, data checks, and corrections | convertdir, findfiles!, remdup!, findflex, checkcols!, definebounds, checkbounds!, findbyname!, findbyposition!, findbytype!, correctDF!, checkDBtype, preptrack!, closest_points, lonextrema, withinbounds
dataprocessing.jl | general data processing | abs, addX!, add_intersections!, find_timespan, get_flightdata, get_DateTimeRoute, get_satdata, interpolate_time, init_dict, trim_vec!
flightdata.jl | load aircraft data | loadVOLPE, loadFA, loadWD, addtrack!, readArchive
lidar.jl | processing CALIOP lidar data | get_lidarheights, get_lidarcolumn, classification, feature_classification, atmosphericinfo
match.jl | match tracks, find intersections | find_intersections, findoverlap, interpolate_trackdata, interpolate_satdata, findXcoords
outputtypes.jl | structs with intersection data or to trigger combined _TrackMatcher_ processes | XMetadata, XData, Intersection, MeasuredData, MeasuredSet, Data, DataSet
primarytypes.jl | structs for primary track data | FlightMetadata, CloudMetadata, PrimaryMetadata, FlightData, FlightTrack, FlightSet, CloudData, CloudTrack, CloudSet, PrimarySet
sattypes.jl | structs with satellite trackdata and observations | SecondaryMetadata, SatData, SatTrack, SatSet, CLay, CPro
TrackMatcher.jl | load dependent packages and incljud files, time zone settings, export functions, type tree/abstract types | —


### Schematics of _TrackMatcher_ runs

The following flow charts give an overview of the function calls performed during loading primary
and secondary data as well as checks that are performed during struct instantiation. Finally, the
flow chart for calculating intersections and storing intersection data is given.

![Programme schematics for loading primary data](FIG/primfiles.png)


![Programme schematics for loading secondary data](FIG/satfiles.png)


![Programme schematics for data checks during struct instantiation](FIG/checkfiles.png)


![Programme schematics for calculating intersections](FIG/Xfiles.png)



###### Navigation
[🏠 Home](Home) | [⏫ Software Details and Adjustments](Software-Details-and-Adjustments) | [🔝 back to top](Source-Files)  
[⏪ Manual](Manual) | [◀ Keyword Arguments](Keyword-Arguments) | [▶ Dependencies](Dependencies) | [⏩ Acknowledgements](Acknowledgements)
