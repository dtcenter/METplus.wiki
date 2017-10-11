## Pre-conditions:

MET-6.0 installed and running

Basic knowledge of MET 6.0 tools

Python 2.7

## Getting the source code:

Retrieve the tar ball from xxxx

Save the tar ball to your desired location on your workstation (where MET 6.0 is installed)

...

## Setting up your configuration files:

in the $METplusHOME/parm/met_config directory:

   - store all your MET config files (i.e. for series analysis, pcp_combine, grid_stat, etc.)

in the $METplusHOME/parm/metplus_config directory:

   three config files:

      - metplus_data.conf

         - filename templates and regex for filenames

      - metplus_runtime.conf

          - var lists, stat lists, configurations, process list

          - anything needed at runtime

      - metplus_system.conf

         - modify the following:

           - METPLUS_BASE (directory where you saved the METplus source code)

           - PARM_BASE (directory where all the MET config files are located)
   
           - PROJ_DIR (project input data directory)

in the $METplusHOME/parm/metplus_use_cases directory:
      
      - qpf directory and feature_relative directories
  
      - add your own examples to this directory

          - name your example directory and under that directory, you should have a configuration file
   
            with the same name as your directory: i.e. qpf/ has a corresponding qpf.conf that encompasses the
      
            configuration information necessary to run all qpf-related use cases

      - examples/ directory contains the configuration files necessary for running specific qpf examples

          -  modify the current config files and add as many of these as you need  

## Running your use case:

    - Running is done by listing the modules needed for your particular use case in the PROCESS_LIST parameter of
  
      the $METplusHOME/parm/metplus_config/metplus_runtime configuration file.

    - cd to directory $METplusHOME/ush

    - invoke master_metplus.py:  ./master_metplus.py







