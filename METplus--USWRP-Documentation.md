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

### Pre-Requisites
* If the input data is in Gempak format, you will need to install GempakToCF to convert them to NetCDF

## Running
* To run MET+, execute the python script that corresponds to the project and pass in the path to the configuration file to use.
* For example:
    >/d1/mccabe/METplus/ush/run_example_uswrp.py --config /d1/mccabe/METplus/parm/hrefmean-vs-mrms-qpe.conf


# Running HREF MEAN (NetCDF) vs. MRMS QPE
## Pre-Processing
* A day of HREF v2 Mean data was contained in a single file in Gempak format
* To be able to run to current version of MET+ on this data, we need to convert to NetCDF and divide the files into separate forecast hours.

### Run GempakToCF to get NetCDF
> mkdir -p  /d1/mccabe/METplus_out_data/uswrp/HREFv2_Mean_day/native/20170622

> java -classpath /d1/mccabe/bin/GempakToCF/netcdfAll-4.3.jar:/d1/mccabe/bin/GempakToCF GempakToCF /d1/mccabe/METplus_in_data/HREFv2_Mean_day/20170622/hrefv2mean_2017062200.grd /d1/mccabe/METplus_out_data/uswrp/HREFv2_Mean_day/native/20170622/hrefv2mean_2017062200.nc

### Run ncks to divide data by forecast hour (in bash)

> mkdir -p /d1/mccabe/METplus_out_data/uswrp/HREFv2_Mean/native/20170622

> for fcst in {1..36}; do

>   idx=$((fcst-1))

>   fpad=`printf %03d $fcst`

>   cmd="/usr/local/nco/bin/ncks /d1/mccabe/METplus_out_data/uswrp/HREFv2_Mean_day/native/hrefv2mean_${d}00.nc -d time,$idx,$idx -o /d1/mccabe/METplus_out_data/uswrp/HREFv2_Mean/native/$d/hrefmean_${d}00f${fpad}.nc"

>   echo $cmd

>   $cmd

> done

## Configuration
* The configuration file used to run this example is called hrefmean-vs-mrms-qpe.conf
* This file defines the following:
    * **START_TIME** : In YYYYMMDDHH format, this defines the first init time that will be processed by MET+
        * i.e. START_TIME=2017062118
    * **END_TIME** : In YYYYMMDDHH format, this defines the last init time that will be processed by MET+
        * i.e. END_TIME=2017062606
    * **TIME_INTERVAL** : In hours, this defines the amount of time to step through between the start and end times.
        * i.e. TIME_INTERVAL=12
    * **LEAD_SEQ** : This defines a list of forecast lead times to evaluate.
        * i.e. LEAD_SEQ=6
    * **MODEL_TYPE** : This defines the model data to evaluate. The value set here determines the names of the other parameters to set.
        * i.e. MODEL_TYPE=HREF_MEAN
    * **FCST_VARS** : This defines a list of variables to compare. This example only compares one variable.
        * i.e. FCST_VARS=APCP
        * Each value specified in this list must have a set of corresponding parameters including the same name.
        * For example, a configuration with 'APCP' in this list must have a parameter named APCP_OBTYPE, APCP_ACCUM, etc.
        * Many of these parameters will be defined in metplus.conf
     * **APCP_OBTYPE** : This defines the observation data to evaluate for a given forecast var.
        * i.e. APCP_OBTYPE=MRMS_QPE
     * **VERIFICATION_GRID** : This defines a file that contains grid information for analysis
        * i.e. VERIFICATION_GRID={CONFIG_DIR}/mask/CONUS_HRRRTLE.nc

# Running PHPT (GRIB2) vs. StageIV
* MET+ is designed to handle grib2 data. When configuring MET+ to process these data, set the (MODEL_TYPE)_INPUT_DIR and (MODEL_TYPE)_BUCKET_DIR to the same directory
* The param file phpt-vs-s4grib.conf is used to configure this evaluation. Similar parameters from the previous example will need to be set.

## Running
> /d1/mccabe/METplus/ush/run_example_uswrp.py --config /d1/mccabe/METplus/parm/phpt-vs-s4grib.conf