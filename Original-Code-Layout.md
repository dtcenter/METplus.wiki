Originally, four scripts are involved with performing a series analysis on model data:

* run_tc_pairs.ksh
* extract_tiles.ksh
* run_series_analysis.ksh
* run_series_analysis_by_lead.ksh

In addition, the adeck and bdeck tracks require processing:
* run_tc_pairs.ksh

Located on eyewall:/d1/SBU/GFS/scripts/MET-TC/
**run_tc_pairs.ksh**


**extract_tiles.ksh**
pre-process storm data to reformat into adeck, then create adeck and bdeck pairings


**run_series_analysis.ksh**
regrid storm track files


**run_series_analysis.ksh**
perform series analysis on the regridded storm track files based on init time (YYYYMMDD_hh)

**run_series_analysis_by_lead.ksh**
perform series analysis on the regridded storm track files created by extract_tiles.ksh
based on lead time (forecast hour)

 

These are all written in Korn shell and invoke MET binaries such as series_analysis and plot_data_plane.
In addition, other applications/utilities are used:

* NCO utility ncap2

* convert

* cut

* tr

* grep