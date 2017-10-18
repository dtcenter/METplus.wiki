
Python errno codes:
Python 2.7:  

https://docs.python.org/2.7/library/errno.html

Python 3.x:

https://docs.python.org/3/library/errno.html

***

Conda Python Jupyter Notebook Instructions
bikegeek edited this page on Nov 2, 2016 · 7 revisions
Pages 10

    Home
    Conda Python Jupyter Notebook Instructions
    Current Use Cases
    Doxygen Information
    GitHub Repo Information
    Instructions for Beta METplus
    METplus Setup QPF
    METplus USWRP Documentation
    Python coding conventions and code analysis tools
    Python References

Add a custom sidebar
Clone this wiki locally

Created by John Halley-Gotway

Listed below are the basic instructions that I used to install conda, python, and jupyter notebook on my RAL desktop machine. These instructions are extracted from the Unidata Python workshop:

https://unidata.github.io/unidata-python-workshop/events/fall2016.html

(1) Install miniconda which is basically a package manager: http://conda.pydata.org/miniconda.html

Workshop instructions: https://github.com/Unidata/unidata-python-workshop/blob/master/presentations/conda.md setenv INSTALL_DIR /d1/johnhg/util

cd $INSTALL_DIR

wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh

chmod +x Miniconda3-latest-Linux-x86_64.sh

./Miniconda3-latest-Linux-x86_64.sh

    Specify installation path

    Conda provides a runtime environment that works well for bash but not c-shell bash

(2) Create a new Python3 playground environment

conda create -n playground python=3

(3) List environments and switch to our new playground

conda env list

source activate playground

(4) Install several python packages

conda install numpy

conda config --add channels conda-forge

conda install metpy

conda install matplotlib

conda install jupyter

(5) Launch jupyter notebook

jupyter notebook&

If it doesn't launch browser, find URL similar to the following and navigate to it through browser:
http://localhost:8888

(6) Clone the Unidata workshop repository:

cd ${INSTALL_DIR}/miniconda3/envs

git clone https://github.com/Unidata/unidata-python-workshop

conda env list

source activate unidata-python-workshop

Conda Cheatsheet (list of useful commands)
