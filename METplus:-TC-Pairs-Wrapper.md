## Original Implementation:
Provided support for the SBU GFS extra tropical cyclone data, which was not in ATCF format.

## Latest Implementation:
Still provides support for the SBU GFS data, but also supports ATCF formatted data, by indicating the TRACK_TYPE under the [config] header in the use case configuration file (or the user's custom configuration file).

Also allows users to run the MET tc-pairs tool with upper-level directories, or by filtering (via the wrapper) and pairing A-deck and B-deck files via the TOP_LEVEL_DIRS = yes|no, the default is 'no'.
