
Information and Notes related to Doxygen use in METplus

METplus is using Doxygen for code documentation to be consistent with 
the NOAA-NCEP-EMC produtil python package.

# How to document the code

Add comments, generate the website, see what it looks like.
* Add comments [Doxygen Home Page](www.doxygen.org)

  http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html#pythonblocks
* Generate the website

        git clone https://www.github.com/NCAR/METplus
        cd METplus/sorc/
        make doc
        cd ../doc

* ReView the html/ directory in your browser

Look Here for some examples
* master_met_plus.py
* run_tc_pairs.py
* TCMPRPlotter.py
* extract_tiles.py
* All produtil package files

[PEP 257](https://www.python.org/dev/peps/pep-0257/) indicates """ for doc strings

**TEMPLATE python file EXAMPLE** 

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

# Doxygen Cliff Notes

------
The """! (bang) UNDOCUMENTED doxygen feature ...allows for doxygen "special commands"
within python "document strings"

    ## starts a doxygen comment
    """! starts doxygen comments and allows for special-commands
-----
Can us @ or \ for doxygen special commands...

----
Comments within the doxygen dox files use
html comments <!-- --> to exclude doxygen processing
or use \cond ... \endcond

# Doxygen Configuration, MAKE, Building and Files in METplus

TBD TBD TBD - Coming Soon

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




 