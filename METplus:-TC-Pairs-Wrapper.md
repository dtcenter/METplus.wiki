## Original Implementation:
Provided a wrapper to MET tc_pairs for the SBU GFS extra tropical cyclone data, which is not in ATCF format.  The SBU data provided for development was organized into date sub-directories with the format YYYYMM and corresponding A-deck and B-deck filenames are similar, thus facilitating the matching of A-deck and B-deck filename pairs when invoking MET tc-pairs: 

amlq2012093018.gfso.0001 

bmlq2012093018.gfso.0001

## Latest Implementation:
Agile #46380, #47725 https://vlab.ncep.noaa.gov/redmine/issues/46380

Still provides support for the SBU GFS data, but also supports ATCF formatted data, by indicating the TRACK_TYPE under the [config] header in the use case configuration file (or the user's custom configuration file).

Also allows users to run the MET tc-pairs tool with upper-level directories, or by filtering (via the wrapper) and pairing A-deck and B-deck files via the TOP_LEVEL_DIRS = yes|no, the default is 'no'.
