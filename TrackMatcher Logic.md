# [Home](Home) / [Software Details and Adjustments](Software-Details-and-Adjustments) / _TrackMatcher_ Logic

TrackMatcher logic and process initiation
-----------------------------------------

_TrackMatcher_ distinguishes between primary and secondary input data. Currently, primary data
consists of single trajectories that are combined in a data set. Sources for trajectories currently
are aircraft track data or cloud track data. Several data sources exist for aircraft data.
The only source for secondary data currently is satellite track data, which consists of a single
long trajectory. For performance reasons, the trajectory is split in segments (called granules) and
stored and processed as such.

From the trajectories of the primary and secondary data sets, intersections are computed. The
general order in _TrackMatcher_ is to:

1. Load the primary data set
2. Load the secondary data set
3. Compute intersections

Constructors for _TrackMatcher_ structs exist that initiate one of the above processes and store the
data in structs. Details can be found in the figure and section about the [type tree](Type-Tree) and
in the [manual](Manual) in the sections about the respective data types.

Moreover, the `MeasuredSet` constructor exist to store both primary and secondary data in `MeasuredData`
and load both data sets in one step. The `DataSet` constructor additionally computes intersection in
all in one step and stores all data in `Data`.

While the latter constructors are very convenient, it is recommended to use them for only small data
sets. For larger data sets, every step should be initiated separately and data should be saved after
each step. If a process is failed or connection is lost to a remote server while running
_TrackMatcher_ in interactive mode, all data from previously completed processes will be lost.



###### Navigation
[🏠 Home](Home) | [⏫ Software Details and Adjustments](Software-Details-and-Adjustments) | [🔝 back to top](TrackMatcher-Logic)  
[⏪ Manual](Manual) | [▶ Keyword Arguments](Keyword-Arguments) | [⏩ Acknowledgements](Acknowledgements)
