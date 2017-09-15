## Background:

series_by_lead.py has been refactored to fix improper behavior observed in the GitHub Issue #3 implementation.  The

metplus.conf configuration file has been modified and extensive modifications have been made to the series_by_lead.py 

source code (addition of SeriesByLead class, some code cleanup, etc).

## Setting up metplus.conf:

The following three keywords must have values defined:

    -FHR_GROUP_BEG 

    -FHR_GROUP_END

    -FHR_GROUP_LABELS

If they are empty, then series_by_lead will perform the series analysis on every forecast hour, rather than groupings 

of forecast hours.

Example:

FHR_GROUP_BEG = 0, 24, 48, 72
FHR_GROUP_END = 18, 42, 66, 72
FHR_GROUP_LABELS = Day1, Day2, Day3, Day4

NOTE: The number of entries in the FHR_GROUP_BEG must equal those in FHR_GROUP_END, and FHR_GROUP_LABELS must contain 

values that do not contain whitespace. 

Configure the remainder of metplus.conf as you typically would, then run series_by_lead as before.



 


 