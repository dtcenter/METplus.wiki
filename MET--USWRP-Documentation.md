# Running MET+ on eyewall
## Location
* The project and data files are currently on eyewall. 
* The source code is in /d1/mccabe/METplus/ush
* The parameter files are in /d1/mccabe/METplus/parm
* The Input data files are in /d1/mccabe/METplus_in_data
* The output data will be written in /d1/mccabe/METplus_out_data
* The log files will be written under the output directory in a subdirectory called 'logs'

## Configuration
* Most of the parameters are found in metplus.conf. These parameters define:
    * Location of MET code to use
    * Input and output data locations
    * Filename templates
    * Paths to non-MET specific executables
    * Default configurations for a MET+ run 
* Once the environment on a new computer is configured, metplus.conf will not need to be changed unless the format of the data set or the environment changes.
* Parameters specific to running a specific data set can be found in other conf files that are named to describe the data being compared.
* metplus.conf will be read by MET+, then the specific conf files will override the parameters that are listed in these files.

## Running
* To run MET+, execute the python script that corresponds to the project and pass in the path to the configuration file to use.
* For example:
    >/d1/mccabe/METplus/ush/run_example_uswrp.py --config /d1/mccabe/METplus/parm/hrefmean-vs-mrms-qpe.conf