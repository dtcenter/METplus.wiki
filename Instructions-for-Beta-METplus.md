[UCAR wiki version of instructions](https://wiki.ucar.edu/display/~minnawin/Beta+METplus+Instructions)

## Pre-conditions:

* MET-6.0 installed and running

* Basic knowledge of MET 6.0 tools

* Python 2.7


## Getting the source code:

Retrieve the source code by "cloning" from the GitHub repository: https://github.com/NCAR/METplus
Instructions for cloning the master branch can be found at: https://github.com/NCAR/METplus/wiki/GitHub-Repo-Information

## Setting up your environment:

You need to add the following information to your .cshrc or .bashrc files

**cshrc:**

Open up your .cshrc and do the following:

* To your PATH, add:<full path to METPlus/ush>

* To your PYTHONPATH, add: {full path to METPlus}/ush:{full path to METPlus}/parm

* To your PATH, add {full path to METplus}/ush

* Optional:

  Add an environment variable, JLOGFILE and set it to wherever you wish to see JLOG files (JLOG files are
  created by the configuration framework, if this isn't set, then output is directed to stdout).



* Source your .cshrc 

e.g. 

* set path = (...other path entries... /home/username/METplus/ush .)

* setenv PYTHONPATH /home/username/METplus/ush:/home/username/METplus/parm:$PYTHONPATH

* setenv PATH /home/username/METplus/ush:$PATH

* optional:

  setenv JLOGFILE <path/to/jlog/files>

* source ~/.cshrc

**bash:**

Open up your .bashrc and do the following:

* To your PATH, add:<full path to METPlus/ush> to the export PATH line

* To your PYTHONPATH, add <full path to METPlus/ush>:<full path to METplus/parm> to the export PYTHONPATH line

* source ~/.bashrc

e.g. 

* export PATH="/home/username/METplus/ush:$PATH"

* export PYTHONPATH="/home/username/METplus/ush:/home/username/METplus/parm:$PYTHONPATH"

* optional:
  
  export JLOGFILE="path/to/jlog/files"


## Directory Structure under METplus

* doc/ - Doxygen documentation

* internal_tests/ - developer tests

* parm/ - where configs live

* README.md - general README

* sorc/ - executables

* ush/ - python scripts

## Setting up your configuration files:

in the $METplusHOME/parm/met_config directory:

   - store all your MET config files:

     - TCPairsETCConfig (for MET tc_pairs)
 
     - SeriesAnalysisConfig_by_init (for MET series_analysis)

     - SeriesAnalysisConfig_by_lead (for MET series_analysis)

in the $METplusHOME/parm/metplus_config directory:

   three config files:

      - metplus_data.conf

         - filename templates and regex for filenames

      - metplus_runtime.conf

          - var lists, stat lists, configurations, process list

          - anything else needed at runtime

      - metplus_system.conf

         - modify the following:

           - METPLUS_BASE (directory where you saved the METplus source code)

           - PARM_BASE (directory where all the MET config files are located)
   
           - PROJ_DIR (project input data directory)

in the $METplusHOME/parm/metplus_use_cases directory:
      
      - currently there is a qpf directory and feature_relative directory
  
      - this is where you can add your own examples

          - name your example directory and under that directory,
            you should have a configuration file
   
            with the same name as your directory: i.e. qpf/ has
            a corresponding qpf.conf that encompasses the
      
            configuration information necessary to run all qpf-related use cases

      - examples/ directory contains the configuration files necessary
        for running specific qpf or feature_relative examples

          -  modify the current config files and add as many of these as you need  

Over-riding configuration settings:

      The values in the metplus_system.conf, metplus_data.conf, and
      metplus_runtime.conf configuration files can be over-ridden
      in the $METplusHOME/parm/metplus_use_cases/<use_case>/<use_case>.conf
      and/or
      $METplusHome/parm/metplus_use_cases/<use_case>/examples/<example_1>.conf

      - Example 1: $METplusHOME/parm/metplus_config/metplus_runtime
        has set OUTPUT_BASE=/d1/workspace/out but for the
        feature_relative use case, output should go in a
        separate directory.  Set OUTPUT_BASE=/d1/feature_relative_workspace/out 
        in $METplusHOME/parm/metplus_use_cases/feature_relative/feature_relative.conf file.  

      - Example 2: all the feature_relative examples can use the
        OUTPUT_BASE=/d1/workspace/out set in the
        $METplusHOME/parm/metplus_config/metplus_runtime, but one feature
        relative example requires the output 
        files to be stored elsewhere.  You can set the 
        OUTPUT_BASE=/d1/someother_workspace/ in 
        $METplusHOME/parm/metplus_use_cases/feature_relative/examples/example1.conf.  
        Now only the output from that example will go to /d1/someother_workspace
        while the output from the other examples will be saved to
        /d1/workspace/out
   
    - invoke master_metplus.py, followed by a list of configuration files (full file path):
      master_metplus.py -c $METplusHOME/parm/metplus_use_cases/feature_relative/feature_relative.conf \
                        -c $METplusHOME/parm/metplus_use_cases/feature_relative/examples/fr_example1.conf

      the feature_relative.conf file contains any information that is specific to all the feature_relative
      examples, and the fr_example1.conf contains information specific to that example.




## Use Case Description
... Tara to add on separate pages and link in here

## Running your use case:

    - Running is done by listing the modules needed for your particular use case in the PROCESS_LIST parameter of
      the $METplusHOME/parm/metplus_config/metplus_runtime configuration file.  
      
## Running QPF Examples
You will need to modify the following parameters in these parameter files (all parameter files are relative to the parm directory):

- metplus_config/metplus_system.conf
  - METPLUS_BASE : the location where you untar MET+

  - MET_BUILD_BASE : location of MET 6.0

  - GEMPAKTOCF_BIN : location of GempakToCF executable. This application is not packaged with MET so it will need to be installed separately

  - Also review the Non-MET executables section to ensure that all of the applications have the correct path that corresponds to your machine


- metplus_config/metplus_runtime.conf
  - *_INPUT_DIR : You will need to set the input directory for each model and observation type you will be running. 
    - Currently implemented models include: HREF_MEAN, NATIONAL_BLEND, PHPT
    - Currently implemented observations include: STAGE4_GRIB, QPE, MRMS_QPE


- metplus_use_cases/qpf/qpf.conf
  - PROJ_DIR : location of input data (will be renamed to INPUT_BASE)

  - OUTPUT_BASE : the directory you want to output data

  - PROCESS_LIST : these are the applications that will run for these use cases. All of the QPF use cases currently run PcpCombine, RegridDataPlane, and GridStat


### For HREF Mean vs. MRMS QPE Example:
- metplus_use_cases/qpf/examples/hrefmean-vs-mrms-qpe.conf
  - INIT_BEG, INIT_END : indicates the start and end times to run

  - INIT_INC : number of seconds between run times. Currently these files come in 12 hour intervals, so this value is set to 43200

  - MODEL_TYPE : set to HREF_MEAN for this example

  - FCST_VARS : list of forecast variables to process

  - *_OBTYPE : there should be a parameter that corresponds to each FCST_VAR set. For example, if FCST_VARS = APCP, then there should be APCP_OBTYPE set. This example has this parameter set to MRMS_QPE

  - LEAD_SEQ : list of forecast leads to process

  - HREF_MEAN_INPUT_DIR : The data in this example was delivered in 1 large Gempak file containing every forecast hour. Preprocessing was done to convert this file to NetCDF then broken up into 1 file per forecast hour.


### For National Blend vs. MRMS QPE Example:
- metplus_use_cases/qpf/examples/nationalblend-vs-mrms-qpe.conf
  - Many of the parameters set in this file are set similarly to the previous example (HREF Mean vs. MRMS QPE). See that example for more information

  - NATIONAL_BLEND_NATIVE_DIR : This needs to be set to the same location as the INPUT_DIR. This is done because the scripts currently check in the native directory to see if a NetCDF file exists. If it does not, then GempakToCF is run on the input directory to generate a NetCDF file in the native directory. This behavior will eventually be simplified so that the configuration is not as complicated.


### Running the QPF Use Cases:
You will need to call master_met_plus.py with 2 configuration files. The first contains parameters specific to the use case (such as QPF). The second contains parameters specific to the evaluation that will be performed (such as HREF Mean vs. MRMS QPE). Eventually we hope to simplify this so that you can simply call the script with the 2nd configuration file and it will be smart enough to source the QPF conf file beforehand.

Assuming MET+ is located in /d1/mccabe/METplus

    cd /d1/mccabe/METplus/ush
    ./master_met_plus.py -c /d1/mccabe/METplus/parm/metplus_use_cases/qpf/qpf.conf -c /d1/mccabeMETplus/parm/metplus_use_cases/qpf/examples/hrefmean-vs-mrms-qpe.conf

### Running Feature Relative Use Cases:

Performing series analyses:
A series analysis can be performed either by init time or by lead time.  

**NOTE:**

We are also planning on implementing functionality so that full path to the parameter files is not necessary. Currently only files in the top level of the parm directory can be specified without a full path.