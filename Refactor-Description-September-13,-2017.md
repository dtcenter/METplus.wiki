## The following code has been refactored and checked into the 'refactor' branch of NCAR/METplus:

### NCAR/METplus/ush

met_util.py

extract_tiles.py

tc_stat_wrapper.py (formerly run_tc_stat.py)

tcmpr_plotter_wrapper.py (formerly TCMPR_plotter.py)

series_by_lead.py

### NCAR/METplus/parm

metplus.conf

## Summary of changes:
The following code has had pep8, pyflakes, and pylint run *pyflakes already checks for pep8 conformity

extract_tiles.py

    -now has ExtractTiles class
    
    -addresses (i.e. rectify or disable unwarranted warnings) some pylint warnings

    -added Doxygen documentation

tc_stat_wrapper.py

    -now has TcStatWrapper class

    -formerly run_tc_stat.py, renamed to more aptly describe it's purpose

    -addresses (i.e. rectify or disable unwarranted warnings) some pylint warnings

    -added Doxygen documentation

series_by_lead.py

    -now has SeriesByLead class

    -bugfix to GitHub Issue #3 improper implementation

    -addresses (i.e. rectify or disable unwarranted warnings) some pylint warnings
 
    -added Doxygen documentation


tcmpr_plotter_wrapper.py

    -now removes any empty directories that persist when input data file doesn't contain data

    -renamed to more aptly describe its function and to conform with naming convention
  
    -added Doxygen documentation

met_util.py

    -changed signatures as a result of making SeriesByLead class in series_by_lead.py

    -addresses (i.e. rectify or disable unwarranted warnings) some pylint warnings

    -added Doxygen documentation


metplus.config

    -updated configuration to support GitHub Issue #3 bug fix, now there are three values that need to be specified
     instead of one:
    
        -FHR_GROUP_BEG

        -FHR_GROUP_END

        -FHR_GROUP_LABELS
     
        -leave these empty if you wish to perform series analysis on the entire range of forecast hour, for each hour
         otherwise, fill these with comma-separated values:
  
            - FHR_GROUP_BEG = 0, 24, 48, 72
              FHR_GROUP_END = 18, 42, 66, 72
              FHR_GROUP_LABELS = Day1, Day2, Day3, Day4
       
            - FHR_GROUP_LABELS must NOT contain any whitespace
