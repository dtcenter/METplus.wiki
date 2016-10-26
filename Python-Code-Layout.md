### Sequence Diagram for Code Overview
[Code overview diagram](Sequence Diagram Code Overview)
### Design Considerations:

* Use Python throughout whenever possible (some MET applications such as Plot Data Plane are still employed)

* Python is open-source

* Python is a language that is easy to read and maintain

* Python has multiple packages and modules that provide support for scientific computing, graphics, etc.

* Python is accepted by operational facilities such as NCEP, etc.

* Avoid any dependencies on third-party Python modules or libraries whenever possible

* Model directory structure after the HWRF directory structure

* Flexible configuration:

* Leverage the ConfigMaster.py module created in-house (RAL, Paul Prestopnik and George McCabe)

* Permits overriding current parameter/configuration values with new values at the command line

### Logging:

* Currently using Python logging to perform basic logging during development and testing

* To Do: investigate the HWRF produtil.py module logging

* Design code to be modular (to allow easier modifications in the future)

### Future compatibility with Python 3:

use from __future__ import

Break up original korn shell scripts into as many independent modules and functions to provide future extensibility

 
### Code Components:

master_met_plus.py (needs to be renamed):

 determines which scripts to invoke for series analysis by lead or series analysis by init


run_tc_pairs.py

Functions:

read_modify_write_file()

 

extract_tiles.py
 Python help extract_tiles.py

create_tile_grid_string()

extract_year_month()

get_storm_ids()

regrid_fcst_anly()

 

series_by_init.py
 Python help for series_by_init.py

analysis_by_init_time()

cleanup_ascii()

get_fcst_file_info()

get_storms_for_init()

 

series_by_lead.py
 Python help series_by_lead.py

analysis_by_lead()

main entry point, invokes other functions

cleanup_lead_ascii()

find_matching_tile()

get_files()

get_min_max()

get_nseries()

get_var_ncfiles()

retrieve_fhr_tiles()

retrieve_nc_files()

 

met_util.py
 Python help for met_util.py

check_for_tiles()

create_ascii_file()

file_exists()

get_filepaths_for_grbfiles()

get_files()

get_logger()

get_name_level()

get_storm_ids()

grep()

mkdir_p()

round_0p5()

round_to_int()

 

string_template_substitution.py


_Note_: Some clean-up is required to consolidate code, create more functions to remove redundant activity, etc.

 
Tests are developer tests:

located in the internal_tests directory:

 

test_extract_tiles_unittest.py

test_archive_date()

test_create_tile_grid_string()

test_extract_year_month()

test_incorrect_year()

 

test_util_unittest.py

test_file_exists()

test_mkdir()

test_negative_round()

test_round_0p5()