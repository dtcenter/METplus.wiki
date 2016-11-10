### Action Items

   * Get series_by_init.py working on dakota (done)
   * Remove hard coding (done)
     * Configurable Field selection is needed (extract_tiles.py) i.e. fields beyond TMP, HGT, PRES (done)
     * Configurable Initialization time in tc_pairs.py (done)
   * Document how to run system so beta users can start playing (done)
   Extract tiles over 2015 winter
   * Make following changes before running series analysis on full dataset
     * Create a new script to call TC-Stat to select all tiles for consideration or tiles based on a subset of tracks (i.e. by date range, basin based on first two letters of storm ID, masking region, intensity error, track error, sign of track error or a combination of some or all of these)  (done)
     * Create a utility to take TC-Stat output with list of storms based on filtering and compare to list of extract tiles directories to pass a list of tiles to series_by_lead.py and series_by_init.py  (done)

### Tier II priorities in no particular order

* Add force overwrite option for extract tiles - flag is already in config file (done)
*     Add templates to the output of extract_tiles.py, series_by_init.py, series_by_lead.py
*     Support for other data: WRF, MRMS radar, data that is netCDF (rather than grib2); can we also support grib?
*     Support grouping of times i.e. 0, 6, 12 as one analysis (currently only have flexibility in the start, end, and increment but no forecast "buckets")
*     Enhance TC-Stat to only keep tracks with specified lead times
*     Add field derivation capability to MET that will interface with python possibly through cython - maybe start by adding entry points into some of the internal classes and libraries (i.e. grid class)
*     Need to be able to plot multiple fields which requires the use of contours
*     Brian's student will provide python graphics with color scales specific to the ExtraTropical Cyclone application
*     Consider what we need to do to make MET+ applicable to other meterorological systems