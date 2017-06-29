
Information and Notes related to Doxygen use in METplus

METplus is using Doxygen for code documentation to be consistent with 
the NOAA-NCEP-EMC produtil python package.

Add comments, generate the website, see what it looks like.

# How to document the code
[Doxygen Home Page](www.doxygen.org)
* Add comments [Doxygen Home Page](www.doxygen.org)
* Generate the website 
    git clone https://www.github.com/NCAR/METplus
    cd METplus/sorc/
    make doc
    cd ../doc
* ReView the html/ directory in your browser

Look at some started METPlus sample file 
master_met_plus.py
run_tc_pairs.py
TCMPRPlotter.py
extract_tiles.py
All produtil package files

[PEP 257](https://www.python.org/dev/peps/pep-0257/)indicates """ for doc strings

    ## starts a doxygen comment
    """! starts doxygen comments and allows for special-commands

The """! (bang) UNDOCUMENTED doxygen feature ...allows for doxygen "special commands"
within python "document strings"

**TEMPLATE EXAMPLE** - look at master_met_plus.py
    #!/usr/bin/env python
   
    # This docstring is now in __doc__ namespace
    """Initial docstring first"""

    from __future__ import (print_function, division )

    ## @namespace extract_tiles
    # @brief Runs  Extracts tiles to be used by series_analysis.
    #
    # Call as follows: 
    # @code{.sh}
    # extract_tils.py [-c /path/to/user.template.conf]
    # @endcode
    #

    ############
    #Some info describing some Global variables

    ## @var logger
    # The logging.Logger for log messages
    logger=None

    def somefunction(logger=None)
    """! this will be brief.

    This will be long and be in the function section"
    @param logger a logging.logger for log messages """"

    #IF Indented ....
        def somefunction(logger=None)
        """! this will be brief.

    This will be long and be in the function section"
    @param logger a logging.logger for log messages """"
## ISSUES

### Issue - ush directory
METplus/ush/ush.dox  ... in the ush/ directory YOU CAN NOT 
use the following for ush

    ## @namespace ush.<filename>
    ie. ## @namespace ush.run_tc_pairs
MUST use
    ## @namespace <filename>
    ie. ## @namespace run_tc_pairs

If you use ush.<filename> than files are referenced
nicely and under the ush directory under the packages tab
but the webpage doesn't generate all the doxygen docs
for that sorc file.




 