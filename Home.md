Welcome to the wiki page for the enhanced Model Evaluation Tools (METplus) verification system!  

METplus is the overarching, or umbrella, repository and hence framework for the Unified Forecast System verification capability. It is intended to be extensible through adding additional capability developed by the community. The core components of the framework include MET, the associated database and display systems called METviewer and METexpress, and a suite of Python wrappers to provide low-level automation and examples, also called use-cases. 
 
Below are some links to help new users become oriented with METplus.
 
# General Information and Documentation
* [METplus project website](https://dtcenter.org/community-code/metplus) at [DTCenter](https://dtcenter.org/): The main user's page for the enhanced Model Evaluation Tools (METplus) verification system and its components.
* [METplus User's Guide](https://metplus.readthedocs.io/en/latest/Users_Guide/index.html): Provided as an aid to users of the Model Evaluation Tools (MET) and it’s companion package METplus Wrappers
* [MET User’s Guide](https://met.readthedocs.io/en/latest/Users_Guide/index.html): Provided as an aid to users of the Model Evaluation Tools (MET). MET is a set of verification tools developed by the Developmental Testbed Center (DTC) for use by the numerical weather prediction community to help them assess and evaluate the performance of numerical weather predictions. It is also the core component of the unified METplus verification framework.
* Other components User’s Guide coming soon!

# METplus Training Resources and Support
* [METplus Training Videos](https://metplus-training.readthedocs.io/en/latest/index.html): The GitHub [repository](https://github.com/dtcenter/METplus-Training) and [video playlist](https://www.youtube.com/playlist?list=PLFqIc1m9FLQxhXulpHJ2YchunengIoFpR) for the online training videos, which describe the use of the METplus Software and its components.
* [METplus online tutorial](https://dtcenter.org/community-code/metplus/online-tutorial): Practical sessions designed to help you learn how to use METplus
* Questions about METplus and its components can be submitted to met_help@ucar.edu.  In late 2020 or early 2021, support will be moving from email support to forum support.

# METplus Components Download and Release Pages
* METplus: [Download and Release Notes](https://github.com/dtcenter/METplus/releases)
* MET: [Download](https://github.com/dtcenter/MET/releases) and [Release Notes](https://dtcenter.github.io/MET/Users_Guide/release-notes.html)
* METviewer: [Download](https://github.com/dtcenter/METviewer/releases) and [Release Notes](http://dtcenter.ucar.edu/met/metviewer/doc/versions.html)
* METplotpy: [Download](https://github.com/dtcenter/METplotpy/releases) and Release Notes (alpha releases only)
* METcalcpy: [Download](https://github.com/dtcenter/METcalcpy/releases) and Release Notes (alpha releases only)
* METdatadb: [Download](https://github.com/dtcenter/METdatadb/releases) and Release Notes (no releases yet)
* METexpress: [Download](https://github.com/dtcenter/METexpress/releases) and Release Notes (no releases yet)

# METplus Components GitHub Repositories
* [METplus](https://github.com/dtcenter/METplus): Components of METplus can be checked out here with checkout_externals.   METplus wrappers is a Python scripting infrastructure around the MET verification tools (and eventually METViewer, a tool used for plotting MET output verification statistics) and this repository contains the Python scripting wrappers.
* [MET](https://github.com/dtcenter/MET):This repository contains the source code for the Model Evaluation Tools package (met), unit test code (test), and scripts used to build and test the code (scripts).
* [METviewer](https://github.com/dtcenter/METviewer): This repository contains the code for the METviewer tool, which reads MET verification statistics output from a database and creates plots using the R statistical package.
* [METplotpy](https://github.com/dtcenter/METplotpy): This repository contains packages for plotting in METplus as stand-alone, or part of METplus use case, METplus wrappers, METexpress, or METviewer. 
* [METcalcpy](https://github.com/dtcenter/METcalcpy): This repository contains scripts for the Python version of statistics calculation functionality of METviewer, METexpress, plotting packages in METplotpy and as stand-alone package for any other application.
* [METdatadb](https://github.com/dtcenter/METdatadb): This repository contains the script for the Python rewrite of capabilities in METviewer.
* [METexpress](https://github.com/dtcenter/METexpress): The repository contains [METexpress](https://metexpress.nws.noaa.gov/) app source code. A METexpress app is a [Meteor](https://www.meteor.com/) app that is based on the [MATS Model Analysis Tool Suite](https://www.esrl.noaa.gov/gsd/mats/) application framework.  These apps are specifically designed to be used to visualize MET data that has been loaded into a METviewer database.

# METplus Components Contributor Support
* [METplus Contributor's Guide](https://metplus.readthedocs.io/en/develop/Contributors_Guide/index.html): The provides information including coding standards, basic components of Python wrappers, how to create your own wrapper, conda environment information, GitHub Workflow, testing, adding use cases, and documentation.
* Other METplus components Contributor’s Guides - coming soon!
* Questions about contributing to METplus and its components can be submitted to met_help@ucar.edu.  In late 2020 or early 2021, support will be moving from email support to forum support.
