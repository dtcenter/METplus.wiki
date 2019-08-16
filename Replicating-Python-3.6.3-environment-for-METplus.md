Replicating a Python 3.x environment using miniconda3 (instructions for bash shell, modify for your supported shell)

1.  Download and install miniconda3 from the Anaconda web site: 

    **https://docs.conda.io/en/latest/miniconda.html**

2.  Follow the installation instructions (link "Installation instructions" under the table of downloadable 
    versions).

3.  Start up your base environment by changing to the bash shell.  (Note, when you install miniconda, make sure 
    you entered 'yes' at the last prompt, which appends to your .bashrc file)

    
    You will see something like this (base)username@host:  
    where the (base) indicates you are at the base conda environment


4.  From the base conda environment, you can create new environments using the create -n <your env name> [packages] [-c <conda channel>]

    or use the environment.yml file found in the repository under the METplus directory:


    _conda env create -f environment.yml_


