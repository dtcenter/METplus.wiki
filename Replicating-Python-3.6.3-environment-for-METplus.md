Replicating a Python 3.x environment using miniconda3 (instructions for bash shell, modify for your supported shell)

1.  Download and install miniconda3 from the Anaconda web site: 

    **https://docs.conda.io/en/latest/miniconda.html**

2.  Follow the installation instructions (link "Installation instructions" under the table of downloadable 
    versions). 

    **Consider** changing the default install location to a partition that has more space available (df -h).

3.  Start up your base environment by changing to the bash shell.  (Note, when you install miniconda, make sure 
    you entered 'yes' at the last prompt, which appends to your .bashrc file)

    
    You will see something like this (base)username@host:  
    where the (base) indicates you are at the base conda environment that contains the basic packages for your version of Python.

    **Note**:

    
     your prompt may look different, based on how you or your system administrator set up your .bashrc
     



4.  From the base conda environment, you can create the Python 3.x environment used by METplus via the environment.yml file found in the repository (under the METplus directory):


    _conda env create -f environment.yml_


   This may take a few minutes to install all the packages specified in the environment.yml file.

5.  To activate the environment (i.e. start working in a Python 3 environment for METplus), enter the following from the (base) prompt:

      _conda activate **name-of-env**_

      Where **name-of-env** is found at the top of the environment.yml file:
          e.g.
          _name: mini3.6.3_
      


