_(this content was originally published on Minna's Tasks)_

### Series Analysis arguments/input:

    series_analysis -fcst file_1...file_n | fcst file list (ASCII file containing the list of gridded fcst files)

                         -obs file_1...file_n | obs file list (ASCII file containing the list of gridded obs files)
                         -out file (netCDF  output file containing computed statistics)
                         -config file SeriesAnalysisConfig file with config settings
                         _optional_:
                         -log file    outputs log messages to specified file
                         -v level     overrides default level of logging (2)
           Table:
           ----------------------------------------------------------------------------------------------
           OUT_DIR   | $PROJ_DIR/series_analysis/series_F$CUR_FHR   |   $PROJ_DIR/series_analysis/$CUR_INIT  
           -fcst     | $FCST_FILES                                  |   $OUT_DIR/$CUR_STORM/FCST_TILE*.grb2
                     | $FCST_FILES = $OUT_DIR/FCST_FILES_F$CUR_FHR  |
                     |                                              |                                                 
           -obs      | $ANLY_FILES                                  |  $OUT_DIR/$CUR_STORM/ANLY_TILE*.grb2
                     | $ANLY_FILES=  $OUT_DIR/ANLY_FILES_F$CUR_FHR  |   
           -config   | SeriesAnalysisConfig_by_lead	            | SeriesAnalysisConfig
           -out	     | $OUT_DIR/series_F$CUR_FHR_$NAME_$LEVEL.nc    |  $OUT_DIR/$CUR_STORM/series_$NAME_$LEVEL.nc
 

### Plot Data Plane:

    plot_data_plane

            input_filename         name of the gridded file to be plotted

            output_filename        name of the output PostScript file to be written

            field_string           defines the data to be plotted from the input file

           _ optional_:

            -color_table   color_table_name

            -plot_range  min max

            -title title_string

            -log file

            -v level


     Table:
     input_filename	| $NC_FILE	| $OUT_DIR/$CUR_STORM/series_$NAME_$LEVEL.nc  

     output_filename	| $PS_FILE	| $OUT_DIR/$CUR_STORM/series_$NAME_$LEVEL_$CUR_STATE.ps  

     fieldstring        | "name=series_cnt_$CUR_STAT level=(\*,\*)"  |"name=series_cnt_$CUR_STAT level=(\*,\*)"  

     -title	        | GFSF$CUR_FHR  |GFSInit$CUR_INIT,storm$CUR_STORM,$FHR_NUM                                    
                        Forecasts(N=$NSERIES),  | Forecasts($FHR_BEG to $FHR_END),$CUR_STAT for $CUR_VAR 
                	$CUR_STAT for $CUR_VAR  |                     
 
                
     -plot_range	|$VMIN $VMAX	 |

 

### Convert

    convert [options ...] file [ [options ...] file ...] [options ...] file  
 
        -rotate	90	90
        -background	white	white
        -flatten	$PS_FILE $PNG_FILE	$OUT_DIR/$CUR_STORM/series_$NAME_$LEVEL_$CUR_STAT.ps  
                        $OUT_DIR/$CUR_STORM/series_$LEVEL_$CUR_STAT.png