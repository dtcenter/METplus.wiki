1.Get the tar file dakota:/d3/personal/jpresto/METPlus.tar

   a. The directories of the tar file are:
       i. METPlus/
           1.parm/ (contains configuration/parameter files)
           2.ush/   (contains scripts)

2.Decide where you would like to put the tar file and copy it to that location
3.Open up your .cshrc (or similar file) and add the following:

   a.To your PYTHONPATH, add: <full path to METPlus/ush>:<full path to METPlus/parm> (replacing the text in <> with the full path)
   b.To your path, add:<full path to METPlus/ush>

4.Source your .cshrc or similar file
5.In the METPlus/parm directory are files called constants_pdef.dakota.py and constants_pdef.eyewall.py (paths are set up to MET applications for each machine).

    If you want to run on dakota, run cp constants_pdef.dakota.py constants_pdef.py
    If you want to run on eyewall, run cp constants_pdef.eyewall.py constants_pdef.py
    You can either customize your options in constants_pdef.py since it is for your own area, or you can override the options in the constants_pdef.py file using your own config file, for example, feature_relative_config_jpresto.py.  You can view the constants_pdef.py file as the "default" and your own config file as a "special case" file or as a "non-shared" file if you're sharing constants_pdef.py with someone else.

6.Look over the fields in the configuration file that you want to modify.  Some likely fields that you'll want to modify for the meeting on 10/20 are:

    PROCESS_LIST - We said we'd likely only want to run through extract_tiles.py.
    OVERWRITE_TRACK - Do you want to overwrite track files if they already exist? Set to "FALSE" or "TRUE"
    TRACK_DATA_SUBDIR_MOD - This is the directory that will store the reformatted track data files.  For starting a new run, I would suggest using your own new location instead of an existing one.  run_tc_pairs.py with create the data in this location.
    TC_PAIRS_DIR - This is the directory that will store the tc_pairs data files.  For starting a new run, I would suggest using your own new location instead of an existing one.  run_tc_pairs.py with create the data in this location.
    OUT_DIR - This is the directory that will store the series_analysis data files.  For starting a new run, I would suggest using your own new location instead of an existing one. I believe extract_tiles.py, series_by_lead.py, and series_by_init.py will all write to this location
    CONFIG_FILE_LEAD - Update your full path to this file.
    CONFIG_FILE_INIT - Update your full path to this file.
    INIT_LIST - Use the initialization times you are interested in for your run.  Obviously, this is not ideal for large runs, like the one we are about to do.  We need to add improved functionality here.  In the meantime, you can use dakota:/d3/personal/jpresto/gen_init_list.py to generate an init list for a specific time period, which you can then copy and paste into the configuration file.  You can run the code with no arguments to get its usage statement.  Here is an example call: gen_init_list.py 20141201 20150331 00 06 12 18
    FHR_BEG, FHR_END, FHR_INC - You may want to change these.

    TC_PAIRS_CONFIG_PATH - Update your full path to this file.

    TRACK_DATA_MOD_FORCE_OVERWRITE - Do you want to override files if they already exist? Set to False or True

    TC_PAIRS_FORCE_OVERWRITE - Do you want to override files if they already exist? Set to False or True

7.Running the code:

    If you're only using constants_pdef.py and not your own config file you can simply run:

        master_met_plus.py

    If you're using your own config file, for example, feature_relative_config_jpresto.py, you can run:

        master_met_plus.py -c feature_relative_config_jpresto.py

Please let me or Minna know if you have any questions.