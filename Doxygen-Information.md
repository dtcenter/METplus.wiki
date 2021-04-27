
Information and Notes related to Doxygen use in METplus

METplus is using Doxygen for code documentation to be consistent with 
the NOAA-NCEP-EMC produtil python package.

# How to document the code

Add comments, generate the website, see what it looks like.
* Add comments [Doxygen Home Page](www.doxygen.org)

  http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html#pythonblocks
* Generate the website

        git clone https://www.github.com/dtcenter/METplus
        cd METplus/docs/doxygen/run
        make doc
        cd ../../_build/html/doxygen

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
    @param logger a logging.logger for log messages """

    #IF Indented ....
        def somefunction(logger=None)
        """! this will be brief.

        This will be long and be in the function section"
        @param logger a logging.logger for log messages """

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

------
METplus/sorc/doc/Doxyfile.in

OPTIMIZE_OUTPUT_JAVA   = YES   (for python packages) \n
EXTRACT_PACKAGE = YES

doxygen -g  generates default Doxyfile 

doxygen -l  generates default DoxygenLayout.xml

-------
Troubleshooting ...
METplus/sorc/doc/Doxyfile.in
Look at the EXTRACT_* variables

Especially EXTRACT_ALL = YES ... will attempt to generate documentation
for everything 

https://www.stack.nl/~dimitri/doxygen/manual/trouble.html 

------
If Adding Images:
If adding images under a new directory, you must also
add the directory to IMAGE_PATH in METplus/sorc/doc/Doxyfile.in
Also, To pull in images you must use the @image special-command

If adding a new image that you want to link to, than you must update
the file METplus/doc/wiki_contents_imagefiles.dox.
This is a dummy file used to pull in the image files using the @image
command, so you can link to it. If you are going to use the image in-line,
than it is not required to add the image to this file.
The @image command places file in-line ...

NOTE: When adding images and regenerating the website, you should
run clean -a or make dist_clean_doc, I have noticed that not doing
so, may not pull in new images ...

-------
How To Create "Packages" tabs which shows the [N] namespaces
on the Website

    ## @namespace   .. need ##

    ##@namespace master_met_plus
    ##@namespace ush   (ush.dox)
    ##@namespace ush.run_tc_pairs  (run_tc_pairs.py), placed under ush namespace in html pages.

are dox files processed automatically: MUST set INPUT =
and possibly FILE_PATTERNS in METplus/sorc/doc/Doxyfile.in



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




 