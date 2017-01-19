### Summary of modules:  
run_tc_pairs.py:  
   * wrapper for tc_pairs, which is used "to match a tropical cyclone model forecast to a  
     corresponding reference dataset" [MET User Reference]  

run_tc_stat.py:
   * a very simple wrapper for MET Tool tc_stat, which provides summary statistics and filtering jobs  
     on TCST output files.
   * pass in the reference to constants_pdef, logger, the argument string consisting of the options and values, and  
     output directory  
   * this is invoked by extract_tiles, series_by_init and series_by_lead

extract_tiles.py 
   * uses data from run_tc_pairs.py as input
   * takes tc_pairs output and regrid the a-track and b-track cyclone to a 30 deg x 30 deg grid 
   * performs filtering as requested in constants_pdef.py  
   * invokes regrid_data_plane to perform any regridding
   * output is stored in EXTRACT_OUT_DIR dir defined in constants_pdef.py
  


series_by_init.py:  
   * performs a series analysis on the specified data based on init times.
   * input is the data created by extract_tiles.py  
   * performs any filtering as requested in constants_pdef.py
   * if filtering is requested and has result

series_by_lead.py:  


met_util.py: