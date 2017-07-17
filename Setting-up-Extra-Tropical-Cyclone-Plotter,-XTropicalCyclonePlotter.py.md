### Modify the metplus.conf file:
* Under the "Input data directories", indicate the location of the TC track data to be considered:
EXTRA_TROP_CYCLONE_INPUT_DIR = {OUTPUT_BASE}/tc_pairs

* Under the " Output directories" section, indicate where you want your output plots to be saved:
EXTRA_TROP_CYCLONE_OUT_DIR = {OUTPUT_BASE}/xtc_plots