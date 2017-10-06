[Description of TcPairsWrapper refactor](https://wiki.ucar.edu/display/%7Eminnawin/Refactor+of+run_tc_pairs.py+to+support+running+by+single+time)

[Description of SeriesByInit refactor](https://wiki.ucar.edu/pages/viewpage.action?pageId=342426347)

### Refactor of METplus configuration files:

NOTE: Minna and Jim (when you get back) - maybe you can take on this refactor once your other work is done being George needs to switch back to other project work??

Concept:
METplus/parm
README (file)

    Change "config" to "met_configs"
    Add metplus_config
        metplus.conf is default right now but we want to break this up
        metplus.conf - sources the 3 .confs (and maybe more)

    metplus_system.conf  - DIR and EXE sections together
    metplus_data.conf - FILENAME templates and REGEX patterns
    metplus_runtime.conf - CONFIG and VARLISTS, anything else needed for runtime

    Suggestion for subdirectory organization

metplus_use_cases (dir)
   ${USECASE}.dir (dir)
       README (file)
       ${USECASE}.conf (file)
       examples (dir)
          ${EXAMLPLE}.conf (file)


Here's the listing of the directory John set up on his laptop during the meeting:

parm

parm/met_config

parm/metplus_config

parm/metplus_config/metplus.conf

parm/metplus_config/metplus_data.conf

parm/metplus_config/metplus_runtime.conf

parm/metplus_config/metplus_system.conf

parm/metplus_config/README

parm/metplus_use_cases

parm/metplus_use_cases/feature_relative

parm/metplus_use_cases/feature_relative/examples

parm/metplus_use_cases/feature_relative/feature_relative.conf

parm/metplus_use_cases/feature_relative/README

parm/metplus_use_cases/qpf

parm/metplus_use_cases/qpf/examples

parm/metplus_use_cases/qpf/examples/hrefmean-vs-mrms-qpe.conf

parm/metplus_use_cases/qpf/examples/hrefmean-vs-qpe.conf

parm/metplus_use_cases/qpf/qpf.conf

parm/metplus_use_cases/qpf/README

parm/README


