# [Home](Home) / [Software Details and Adjustments](Software-Details-and-Adjustments) / Keyword Arguments

Keyword Arguments of constructors
---------------------------------

The following tables summarise all the keyword arguments that are used in _TrackMatcher_ constructors.

### Parameters for FlightSet, CloudSet, SatSet, and Intersection

Parameter | Unit | Data type | Default value | Description
----------|:----:|:----------|:-------------:|:-----------
savedir | — |  `Union{String,Bool}` | `"abs"` | Save directories and file names as absolute paths (`"abs"`, default), relative paths (`"rel"`) or as given by user without saving additional observations.
remarks | — | `Any` | `nothing` | Any remarks or data attached to the FlightDB metadata.


### Parameters for FlightSet

Parameter | Unit | Data type | Default value | Description
----------|:----:|:----------|:-------------:|:-----------
altmin | m |  `Real` | `5000` | Threshold for minimum altitude in meters below which track data are ignored.
odelim | — | `Union{Nothing,Char,String}` | `nothing` | Delimiter for csv input files regarding webdata in FlightSet. The default value nothing causes automatic delimiter detection by the CSV package.


### Parameters for CloudSet

Parameter | Unit | Data type | Default value | Description
----------|:----:|:----------|:-------------:|:-----------
structname | — | `String` | `"cloud"` | Name for top layer struct in mat files with cloud tracking data.


### Parameters for SatSet

Parameter | Unit | Data type | Default value | Description
----------|:----:|:----------|:-------------:|:-----------
type | — | `Symbol` | `:undef"` | Used to force either cloud layer (CLay) or profile (CPro) data, otherwise the type is inferred from the majority of the first 50 input files.


### Parameters for Intersection

Parameter | Unit | Data type | Default value | Description
----------|:----:|:----------|:-------------:|:-----------
savesecondtype | — | `Bool` | `false` | __Arg, not kwarg!__ | When set to `true`, saves both cloud layer and profile data, by default only the type used in SatSet is saved.
maxtimediff | min | `Int` | `30` | Accepted time delay between the primary and secondary tracks at intercepts.
primspan | — | `Int` | `0` | Stores ±`primspan` data points along the primary track closest to the intercept point (`0` = only the data point closest to the intercept is saved).
secspan| — | `Int` | `15` | Stores ±`secspan` data points along the primary track closest to the intercept point (`0` = only the data point closest to the intercept is saved).
lidarrange | m | `Tuple{Real,Real}` | `(15_000,-Inf)` | (upper, lower) height level between which CALIPSO data are considered; `(Inf, -Inf)` considers all data.
stepwidth | ° | `Real` | `0.01` | Step width used for initial track interpolation in the distance function.
Xradius | m | `Real` | `20_000` | Radius around an intercept point within which only the most accurate intercept computation is considered for multiple finds.
expdist | m | `Real` | `Inf` | Calculations for which the closest measured track point is above the expdist threshold are disregarded (Inf = all calculations are considered).
atol | ° | `Real` | `0.1` | Absolute tolerance to increase the bounding box around primary tracks by atol degrees.



###### Navigation
[🏠 Home](Home) | [⏫ Software Details and Adjustments](Software-Details-and-Adjustments) | [🔝 back to top](Keyword-Arguments)  
[⏪ Manual](Manual) | [◀ _TrackMatcher_ Logic](TrackMatcher-Logic) | [▶ Source Files](Source-Files) | [⏩ Acknowledgements](Acknowledgements)
