Issues:

constants_pdef.py organization
* VAR_LIST already defines the variables of interest, extract the variables from this source to subset the fields from  the grib2 files in extract_tiles (currently, the user has to define this in the GRIB2_RECORDS, which is redundant)

* Pass STAT_LIST and VAR_LIST to MET config files via set environment variables (e.g. $NAME environment variable is used
  by the MET config file SeriesAnalysisConfig. )
* 