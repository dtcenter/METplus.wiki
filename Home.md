# References
## Python
* [Conda + Python + Jupyter Notebook Instructions](https://github.com/NCAR/METPlus/wiki/Conda%20+%20Python%20+%20Jupyter%20Notebook%20Instructions)  

* Set up jupyter to also run with Python 2.7:  
  Follow instructions from above link, except after creating and activating your env, install the ipykernel:  
    conda create -n metplus_py27 python=2.7  
    source activate metplus_py27  
    conda install notebook ipykernel  
    ipython kernel install --user  
    continue installing the other packages:  
    conda install numpy  
    ...etc.  

  Now you should be able to select either Python2 or Python3 when creating a new notebook
   

 
* Accessing jupyter notebook running on 'eyewall' from your workstation, see this reference:  
http://www.learn4master.com/tools/jupyter-notebook/how-to-access-ipython-notebook-running-on-remote-server  

(use the cname for eyewall when creating an ssh tunnel)

* [Conda Cheetsheet](http://conda.pydata.org/docs/_downloads/conda-cheatsheet.pdf)

## HWRF Python Scripting documentation:

* http://www.emc.ncep.noaa.gov/HWRF/scripts/

## Released HWRF Scripts:
* http://www.dtcenter.org/HurrWRF/users/downloads/HWRF_releases/V3.7a/HWRF_v3.7a_hwrfrun.tar.gz

# Documentation

## Coding Conventions
[Python Coding Conventions and Code Analysis Tools](https://github.com/NCAR/METplus/wiki/Python-coding-conventions-and-code-analysis-tools)

## Instructions/How-To's
 
Filtering data via MET tc_stat:
* [run_tc_stat.py](https://github.com/NCAR/METplus/wiki/Initial-How-to-for-run_tc_stat.py)

Initial test for Alpha METplus
* [Initial Test Documentation](https://github.com/NCAR/METplus/wiki/Documentation-for-Initial-Test)

## Design Docs
* [Original code layout](https://github.com/NCAR/METplus/wiki/Original-Code-Layout)
* [Python Code Layout for Alpha version](https://github.com/NCAR/METplus/wiki/Python-Code-Layout)
* [Activity and Sequence Diagrams](https://github.com/NCAR/METplus/wiki/Activity-and-Sequence-Diagrams)

## Notes
* [Refined requirements and tasks from Meeting with Tara on November 29, 2016](https://github.com/NCAR/METplus/wiki/Refined-requirements-and-tasks-from-Meeting-with-Tara-on-November-29,-2016)
* [Requirements from Meeting with Brian Colle on October 12, 2016](https://github.com/NCAR/METplus/wiki/Requirements-from-Meeting-with-Brian-Colle-on-October-12,-2016)
[Initial Logging Design](Initial Logging Design)
* [Series Analysis by lead time vs init time](https://github.com/NCAR/METplus/wiki/Series-Analysis-by-lead-time-vs-init-time)

## GitHub Repository 
[GitHub Repo Information](https://github.com/NCAR/METplus/wiki/GitHub-Repo-Information)
