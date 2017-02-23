### Directory Structure - Notes from Michelle
* **/bin**: MET scripts
* **/parm/met_config**: MET config files
* **/xml**: Main XMLs for rocoto workflows
* **/xml/tasks**: The main XML is high level and sources additional "mini" XMLs for each task; this directory is where the task XMLs live (and where a lot of the environment variables specific for MET are set)
* **/util/gmtb_utils**: HWRF-leveraged python scripts to pull and archive data, etc.