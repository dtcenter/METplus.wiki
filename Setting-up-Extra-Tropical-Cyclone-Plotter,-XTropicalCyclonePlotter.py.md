### Modify the metplus.conf file:
* Under the "Input data directories" section, indicate the location of the TC track data to be considered:

> EXTRA_TROP_CYCLONE_INPUT_DIR = {OUTPUT_BASE}/tc_pairs

* Under the " Output directories" section, indicate where you want your output plots to be saved:

> EXTRA_TROP_CYCLONE_OUT_DIR = {OUTPUT_BASE}/xtc_plots

Under the "EXTRA TROPICAL CYCLONE PLOT OPTIONS..." section, 
* Set the init date of interest:

> EXTRA_TROP_CYCLONE_INIT_DATE = 20150111

* Set the lead hour, model of interest, region of interest (only global is supported), and the title for your plot:
>  #only 00, 06, 12, and 18z are supported in NOAA website, so for consistency, these are the only options for METplus.

> EXTRA_TROP_CYCLONE_LEAD_HR = 00
> EXTRA_TROP_CYCLONE_MODEL = GFSO
> EXTRA_TROP_CYCLONE_REGION_OF_INTEREST = GLOBAL
> EXTRA_TROP_CYCLONE_PLOT_TITLE = Model Forecast Storm Tracks

***

* **DO NOT** change the following EXTRA_TROP_CYCLONE_xxx projection parameter options. We are currently using what NOAA/EMC is using (to mimic the look and feel of the NOAA/EMC web site created by GuangPing).  Make sure the EXTRA_TROP_CYCLONE_xxx parameters are set to the following:
> 
>  #Indicate the projection name
>  #cylindrical equal area
>  #Cylindrical projection, used by NOAA/EMC

> EXTRA_TROP_CYCLONE_PROJECTION = cyl

> 
>   Indicate the projection parameters that correspond to your projection, currently, these
>   parameter values correspond to the cyclindrical projection used by NOAA/EMC.
> 
> EXTRA_TROP_CYCLONE_LLCRNRLON = 0
> EXTRA_TROP_CYCLONE_LLCRNRLAT = -90
> EXTRA_TROP_CYCLONE_URCRNRLON = 360
> EXTRA_TROP_CYCLONE_URCRNRLAT = 90
> EXTRA_TROP_CYCLONE_RESOLUTION = c

***
Running the script to generate a plot:

Make sure you are using the python in /usr/local/python/bin/python to ensure that all the necessary modules are available:

> /usr/local/python/bin/python XTropicalCyclonePlotter.py

Matplotlib will generate a pop-up window where you can view your plot and zoom and pan to areas of interest.
Your plot will be saved as a .png file in the directory you indicated in the metplus.conf file, with name of format YYYYMMDD_cyl.png, where YYYYMMDD is the init date of interest and 'cyl' is the projection.