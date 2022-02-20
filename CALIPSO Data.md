# [Home](Home) / [Manual](Manual) / [Input Data](Input-Data) / CALIPSO Data

Introduction
------------

_TrackMatcher_ uses CALIPSO data as provided by the
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/).
In particular, the cloud layer (`CLay`) and profile (`CPro`) data version `4.x`
averaged over 5km are used. Both datasets can be used to calculate all intersections
between the CALIPSO satellite and aircraft trajectories in each flight database
and determine the occurrences of pre-existing clouds at the intersection.

__It is imperative that the folder structure and naming scheme of the folders/files
are kept as provided by the
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/)
to ensure the _TrackMatcher_ software works as intended and without failure.__

The following naming convention is used:

```
[333m/01km/05km][CLay/CPro].v4.<xx>/<yyyy>/<yyyy>_<mm>_<dd>/CAL_LID_L2_[333m/01km/05km][CLay/CPro]-Standard-V4-<xx>.<yyyy>-<mm>-<dd>T<HH>-<MM>-<SS>ZN.hdf

where
[333m/01km/05km] ... horizontal averaging (tested for 05km)
[CLay/CPro] ........ product type (tested for cloud layers and profiles)
<xx> ............... subversion of the analysis product (tested for 4.10 and 4.20)
<yyyy> ............. 4-digit year
<mm> ............... 2-digit number of month
<dd> ............... 2-digit number of day
<HH> ............... 2-digit number of hour
<MM> ............... 2-digit number of minute
<SS> ............... 2-digit number of second
```

Data Format
-----------

CALIPSO data are provided as `HDF4` files split into granules and saved to
separate folders for each day. To read `HDF4` files, _TrackMatcher_ currently
uses `MATLAB` and the `MATLAB` package. Therefore, a lincensed `MATLAB` version
needs to be installed when using _TrackMatcher_.

For the calculation of the intersections, only `Latitude`, `Longitude`, and the
`Profile_UTC_Time` are needed. The occurrence of pre-existing cirrus clouds is 
checked with the `Atmospheric_Volume_Description` at flight level for the `CPro` data, 
and the `Feature_Classification_Flags` together with the 
`Layer_Top_Altitude`/`Layer_Base_Altitude` for the `CLay` data.

Additional CALIPSO data are stored only in the vicinity of intersections as described
in the [overview](Overview) and [intersection](Intersection-Data) section. Current CALIPSO
data used by _TrackMatcher_ are explained in detail in the [next section](Data-Processing).



###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Input Data](Input-Data) | [🔝 back to top](CALIPSO-Data)  
[⏪ Overview](Overview) | [◀ Cloud-Track Data](Cloud-Track-Data) | [▶ Data Processing](Data-Processing) | [⏩ Software Details](Software-Details-and-Adjustments)
