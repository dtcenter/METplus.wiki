## Directory Structure - Notes from Michelle
* **/bin**: MET scripts (written by Jamie and myself)
* **/parm/met_config**: MET config files
* **/xml**: Main XMLs for rocoto workflows
* **/xml/tasks**: The main XML is high level and sources additional "mini" XMLs for each task; this directory is where the task XMLs live (and where a lot of the environment variables specific for MET are set)
* **/util/gmtb_utils**: HWRF-leveraged python scripts to pull and archive data, etc.

* We just got done with a big test, and we haven't wrapped it all up yet (so there is a bit more "clutter" than normal!). Under the XML directory, there are a number of XMLs; the ones I would focus on are (both perform the same verification):
* **GFS_VX.xml**: what we used to verify and make python graphics for the operational GFS data (for JJA 2016)
* **GFS_RUN_sasctrl.xml**: the XML we used to run the end-to-end system (forecast, post, vx, and graphics). 

## GFS_VX.xml

* Beginning of file sets up locations for code and data
* Each task is individually defined in a tasks/.ent file (theia:/scratch4/BMC/gmtb/gmtb-tierIII/xml/tasks/)
* It looks like &gfs_fcst_in_task; for example, corresponds to input_gfsfcst.ent
### Calls
1. (&gfs_fcst_in_task = input_gfsfcst.ent)