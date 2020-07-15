This page contains all of the release notes for METplus Wrappers.

# METplus Wrappers v3.1 Beta 2 Release Notes:

## Bugfixes
* Running EnsembleStat then GridStat fails when PCPCombine is also run ([#509](https://github.com/NCAR/METplus/issues/509))
* All changes included in 3.0.1 and 3.0.2 bugfix releases:
  * https://github.com/ncar/metplus/issues?q=is%3Aissue+sort%3Aupdated-desc+is%3Aclosed+milestone%3A%22METplus-3.0.1+Bugfix+Release%22
  * https://github.com/ncar/metplus/issues?q=is%3Aissue+sort%3Aupdated-desc+is%3Aclosed+milestone%3A%22METplus-3.0.2+Bugfix+Release%22

## New Wrappers:
* TCRMW ([#437](https://github.com/NCAR/METplus/issues/437))
* Point2Grid ([#405](https://github.com/NCAR/METplus/issues/405))
* GenVxMask ([#387](https://github.com/NCAR/METplus/issues/387))
* Grid-Diag ([#490](https://github.com/NCAR/METplus/issues/490))

## New Use Cases:
* StatAnalysis use case to demonstrate using Python Embedding ([#492](https://github.com/NCAR/METplus/issues/492))
* Develop new SWPC use case using_gen_vx_mask ([#427](https://github.com/NCAR/METplus/issues/427))
* Create a Feature Relative Use Case with User Diagnostics ([#522](https://github.com/NCAR/METplus/issues/522))
* Develop Surrogate Severe Calculation use-case ([#413](https://github.com/NCAR/METplus/issues/413))

## Enhancements
* GenVxMask wrapper doesn't handle commas within command line arguments properly ([#454](https://github.com/NCAR/METplus/issues/454))
* Enhance PointStat to process one field at a time ([#451](https://github.com/NCAR/METplus/issues/451))
* GridStat and other wrappers set input dir to OUTPUT_BASE if not set ([#446](https://github.com/NCAR/METplus/issues/446))
* Add curl possibility to build_components build MET script ([#513](https://github.com/NCAR/METplus/issues/513))
* Change the shebang lines from "#!/usr/bin/env python" to "#!/usr/bin/env python3" ([#503](https://github.com/NCAR/METplus/issues/503))
* Add variable MET_BIN_DIR to replace {MET_INSTALL_DIR}/bin in the code ([#502](https://github.com/NCAR/METplus/issues/502))
* File window functionality gives useful message if not enough information provided in filename template ([#517](https://github.com/NCAR/METplus/issues/517))
* Enable METplus to only process certain months of a year ([#512](https://github.com/NCAR/METplus/issues/512))
* Enhance StatAnalysis/MakePlots to support use defined templates in plotting scripts ([#500](https://github.com/NCAR/METplus/issues/500))
* Create Docker image for METplus release ([#498](https://github.com/NCAR/METplus/issues/498))
* StatAnalysis wrapper no longer silently fails when no field information is provided ([#422](https://github.com/NCAR/METplus/issues/422))
* Allow regrid_data_plane wrapper to input multiple fields ([#421](https://github.com/NCAR/METplus/issues/421))
* Expand support for begin_end_incr syntax ([#404](https://github.com/NCAR/METplus/issues/404))
* Clean up StringSub/StringExtract calls ([#343](https://github.com/NCAR/METplus/issues/343))
* Rearrange ush with subdirs ([#311](https://github.com/NCAR/METplus/issues/311))

## Internal
* Change mouse over text for use cases to include config file name ([#400](https://github.com/NCAR/METplus/issues/400))
* Setup Initial Integration Test Framework - Travis CI ([#185](https://github.com/NCAR/METplus/issues/185))
* Setup new location to house INPUT DATA for testing ([#461](https://github.com/NCAR/METplus/issues/461))
* Split up use case tests so it can be run on Travis ([#460](https://github.com/NCAR/METplus/issues/460))
* Update Tutorial Chapter 4 for MET 9.0, METplus 3.0 ([#428](https://github.com/NCAR/METplus/issues/428))
* Reorganize sphinx documentation files ([#418](https://github.com/NCAR/METplus/issues/418))


# METplus v3.0.3 Bugfix Release Notes:

## Bugfixes
* Added variable MET_BIN_DIR to replace {MET_INSTALL_DIR}/bin in the code.  Users can now have their executables in a different directory, such as "exec".

# METplus v3.0.2 Bugfix Release Notes:

## Bugfixes
* Unset LOG_*_VERBOSITY (i.e. LOG_GRID_STAT_VERBOSITY) in use case files to prevent these values from taking precedence over user setting LOG_MET_VERBOSITY.
* Added input data needed to run online tutorial content.

# METplus Wrappers v3.0.1 Release Notes:

## Bugfixes
* Fixed {now} functionality in [INIT/VALID]_[BEG/END]
* Fixed formatting for field level in StatAnalysis wrapper
* Updated MODE Time Domain use cases to produce better results

# METplus Wrappers v3.0 Release Notes:

## General
* Moved to using Python 3.6.3 or higher.
* Reorganization of use case directory structure - see https://ncar.github.io/METplus/Users_Guide/usecases.html
* Support for Python Embedding:
    * For supplying gridded input data to MET tools: PCPCombine, RegridDataPlane, PointStat, etc.
    * For MET tools that accept multiple input files: SeriesAnalysis, EnsembleStat,and MTD
    * For reading point observations via ASCII2NC
* Documentation moved online using GitHub Pages: https://ncar.github.io/METplus
    * Addition of Contributor's Guide
* Logging:
    * Enhanced log output to include MET command and required environment variables in the MET tool log file. (#374)
    * Improved logging to help debugging by listing expected file path and reporting error count for each wrapper (#289)


## Wrapper Specific
* ASCII2NC (#263)
    * New wrapper
* SeriesAnalysis (#381)
    * New wrapper
* PyEmbedIngester (#281)
    * New wrapper
    * Added to allow python embedding for multiple data sources
* PcpCombine
    * Supports custom user-defined commands to build atypical use case calls (#212)
    * Supports bucket dumping (#305)
    * Supports constant initialization time for processing forecast data
* PB2NC
    * New configuration variables PB2NC_VALID_[BEG/END] to set -valid_beg and -valid_end command line args (#338)
* PointStat
    * New configuration variables POINT_STAT_OBS_VALID_[BEG/END] to set -obs_valid_beg and -obs_valid_end command line arguments.
* RegridDataPlane
    * Support gaussian command line arguments via METplus (#367)

## Configuration
* User environment variables ([user_env_vars]) and [FCST/OBS]\_VAR<n>\_[NAME/LEVEL/OPTIONS] now support filename template syntax, i.e. {valid?fmt=%Y%m%d%H} (#267)
* Added support for month, year, and sub-hourly intervals for [INIT/VALID]_INCREMENT and LEAD_SEQ (#292, #298)
* Configuration Name Changes:
    * Many configuration variable names have changed to conform to naming conventions (#306, #312, etc). 
    * Added utilities and instructions to assist with transitioning old configuration files to run using METplus 3.0: https://ncar.github.io/METplus/Users_Guide/installation.html#updating-configuration-files-handling-deprecated-configuration-variables
* New General configuration options:
    * <MET-tool>_REGRID_TO_GRID options for GridStat, EnsembleStat, MODE, MTD, SeriesAnalysis (#339)
    * <MET-tool>_OUTPUT_PREFIX for GridStat, PointStat, EnsembleStat, MODE, and MTD (#351).
    * Support wrapper specific field info lists - [FCST/OBS]_<MET-tool>_VAR<n>_[NAME/LEVELS/OPTIONS/THRESH] supported to allow different lists for each wrapper. Applies to GridStat, PointStat, EnsembleStat, MODE, and MTD (#378).
    * Support for custom string list for each wrapper to allow tool to be called multiple times per run time (#383). See https://ncar.github.io/METplus/Users_Guide/systemconfiguration.html#custom-looping

## Bugfixes
* ExtractTiles wrapper now checks for empty file list rather than an empty directory,  (#277)
* PCPCombine subtract mode will call add method with 1 file if processing accumulation data and the lead time is equal to the desired accumulation
* PCPCombine add mode forecast GRIB input
* PCPCombine sum mode no longer fails when input level is not explicitly specified
* PCPCombine now sets additional field options in -add mode using [FCST/OBS]_PCP_COMBINE_INPUT_OPTIONS (#390)
* Feature relative config files no longer defines variable names and levels via VAR_LIST. Now employ the same syntax as other wrappers: BOTH_VAR1_NAME, BOTH_VAR1_LEVELS, BOTH_VAR2_NAME, BOTH_VAR2_LEVELS, etc. (#143)
* SeriesAnalysis wrappers, use the STAGING_DIR rather than the TMP dir for storing intermediate files and remove these files before exiting the wrapper. (#341)
* SeriesByLead wrapper no longer creates temporary subdirectories based on the current process id, as this prevented the wrapper from being run stand-alone using pre-existing data (#332)
* SeriesByInit wrapper no longer creates temporary subdirectories based on the current process id, as this prevented the wrapper from being run stand-alone using pre-existing data (#333)


# METplus Wrappers v2.2 Release Notes:

## Configuration:

* Configuration variables that previously had to be specified in seconds (such as OBS_WINDOW_END)
 can now be specified in minutes or hours by adding M or H respectively to the number, 
 i.e. 3600 = 60M = 1H

* Non-MET executables (such as rm) no longer need to be specified with a full path in the
 configuration files. Default values are now the name of the executable. If the executable
 is found in the user environment path, the scripts will automatically find it.

## Wrapper Specific:

* TcPairs wrapper has been updated to be more flexible and handle more use cases.

# METplus Wrappers v2.1.1 Release Notes:

## General:

* Fixed bug in filename templates where a file with the same number of characters in between tags are considered a valid file even if the characters differ, i.e. template = {valid?fmt=%Y}\_dog\_{valid?fmt%m} would treat both 2017_dog_02 and 2017_cat_02 as valid files when it should only consider 2017_dog_02 to be a valid file. This only applies when using file windows to determine which files are vaild (See “Using Windows to Find Valid Files” in section 4.3.3).

* Removed requirement for non-MET executables to exist on the system for wrappers that don't need to use them. For example, if a use case doesn't use wgrib2, setting the path to the executable correctly is not required.

# METplus v2.1 Release Notes:

## Configuration:

* Added gather_by_date.conf for grid-to-grid and grid-to-obs use cases

* Created specific directory for plotting use case config files

* Added error checking so it is more clear what config items need to be added or changed to run

* Renamed many config variables for clarity

    * Variables specific to a wrapper will contain the app name in the variable name

    * Error message at startup listing all deprecated config items and the suggested new item to use

* MET configuration files updated to contain new default values that were recently added

* Current time environment variables set to be used in MET or METplus config files if needed (See section describing Timing Control).

* Added INIT_SEQ for looping by valid time to calculate forecast lead list (instead of specifying with LEAD_SEQ)

* Adding window begin and end variables for individual wrappers instead of having the same window for every wrapper (See OBS_WINDOW_BEGIN and OBS_WINDOW_END in section describing A-Z Config Glossary)

* Added option to skip processing of a file in some wrappers (i.e. pb2nc or regrid_data_plane) if the output file already exists (See PB2NC_SKIP_IF_OUTPUT_EXISTS in section describing A-Z Config Glossary)

## Wrapper specific:

* MakePlots

    * Reworked following the changes to the work done on stat_analysis_wrapper.py

* StatAnalysis

    * Reworked to give users greater use of the MET stat_analysis tool

* PcpCombine

    * Added support for -derive mode

    * Fixed bugs in -subtract mode and -sum mode

* PB2NC

    * Refactored to allow looping by valid time and utilize filename templates instead of regex

* PointStat

    * Refactored to allow looping by valid time and utilize filename templates instead of regex

    * Added verification mask and neighborhood width/shape configurations

* EnsembleStat

    * Refactored to allow looping by valid time

* GridStat

    * Added verification mask and neighborhood width/shape configurations

* SeriesByLead

    * Changed configuration names for forecast hour to more closely match other wrappers (See LEAD_SEQ_[N], LEAD_SEQ_[N]_LABEL, SERIES_BY_LEAD_GROUP_FCSTS, and LEAD_SEQ in section describing A-Z Config Glossary)

## General:

* Improved string template substitution and extraction functionality to be more flexible and to allow time shifting/truncating (See section describing Directory and Filename Template Info)

• Improve timed handling so filename templates can be more flexible

• Added 'now' time item to allow start and end time of run to be defined relative to the current time at execution (See section describing Timing Control)

• Logfiles now contains METplus version number and start/end logs to easily discern multiple runs within a single log file

• Various bug fixes

# METplus v2.0.4 Release Notes:

## Configuration:

* Updated config files to match sample data directory structure

## General:

* Moved large mask files from repository to sample data tarballs

* Improved logging message clarity

* List METplus version number in final configuration file and logging output

# METplus v2.0.3 Release Notes:

## Configuration:

* Added DO_NOT_RUN_EXE config variable to prevent applications from actually running

* Added LOG_TIMESTAMP_USE_RUNTIME config variable to use data time in log file names instead of run time

* METPLUS_BASE config variable is automatically set to the location METplus is being run

* Added automatically generated CLOCK_TIME config variable to keep track of time METplus was run

## Wrapper specific: 

* Mode

    * new python wrapper for MET tool mode

* MTD

    * new python wrapper for MET tool mtd (mode time domain)

* PcpCombine

    * Threshold values specified in the config files now require a comparison operator (>,>=,==,!=,<,<=,gt,ge,eq,ne,lt,le) Previously _THRESH values were assumed to use >= by pcp_combine

* GridStat

    * grid_stat will now process all name/level/threshold combinations in a single run if desired (some cases require splitting up calls to grid_stat, such as processing probabilistic forecasts or precip accumulations)

    * Added probability threshold configs for grid_stat probabilistic forecast evaluation

## General:

* Compressed input files with certain file extensions (gz, zip, bz2) will be automatically uncompressed and placed into a staging area for use in METplus (with option to scrub staging directory after run) - Gempak files now can automatically be converted to NetCDF for use in METplus (See [FCST/OBS]_[MET-APP]_DATATYPE)

* NetCDF field levels can now be specified in config files, i.e. (0,0,*,*). NOTE: Quotes around these items are required

* Updated MET config files to use MET 8.0

* Cleanup of plotting scripts

# METplus v2.0.2 Release Notes:

## Wrapper specific:

* GridStat

    * Forecast lead time set in environment as FCST_TIME to be read by grid_stat MET config file

## General:

* Users can define custom environment variables in METplus config files to be used in MET config files. (See section describing User Defined Config [sec:SC_User_Defined_Config])

# METplus v2.0.1 Release Notes:

## Configuration:

* OBS_WINDOW_BEG in PointStat wrapper, grid_to_obs.conf changed to OBS_WINDOW_BEGIN

## Wrapper specific:

* PcpCombine

    * fixed bug selecting accumulation files.

    * sum method and file template matching.

## General:

* Fixed typo in variable name in getraw_interp function.

# METplus v2.0 Release Notes:

## Wrapper specific:

* TcStat

    * can now be run stand-alone

* TcPairs

    * can now read ATCF input file formats

    * support for numerous input file naming conventions 

    * support for input data organized into one directory or subdirectories with date information in the name

* CyclonePlotter

    * replaced the dependency on Basemap toolkits (which are unstable on some platforms) with Cartopy for map rendering

* TCMPRPlotter

    * now supports whitespace in plot title, sub-title, and legend

* PB2NC

    * new python wrapper for the MET tool pb2nc

* PointStat

    * new python wrapper for the MET tool point_stat