
# Python errno codes:
Python 2.7:  

https://docs.python.org/2.7/library/errno.html

Python 3.x:

https://docs.python.org/3/library/errno.html

***

## Conda Python Jupyter Notebook Instructions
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


***

## Python coding conventions and code analysis tools
bikegeek edited this page on Aug 17 · 48 revisions
Pages 9

    Home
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
NCEP Coding Standards

    NCEP Coding Standards [Version 2016a](Https://github.com/NCAR/METplus/blob/master/doc/NCEP_Coding_Standards.pdf)[Version 2016a](HTTPS://github.com/NCAR/METplus/blob/master/doc/NCEP_Coding_Standards.pdf)
    Based on Google Python Style Guide

Python Coding Conventions

PEP-8 Style Guide

Checking for PEP-8 style:

*run command: pep8 source-code-to-analyze

Python code analysis tools

    currently installed in virtual environment on 'eyewall'

Static:

pylint

    pip install pylint or conda install pylint

    pylint.org

    checks for code errors

    pylint pep8 code-to-analyze will check for errors as well as PEP-8 style code

pyflakes

    pip install pyflakes or conda install pyflakes

    parses code rather than importing code, therefore OK to use on modules with side-effects

    checks for code errors

    faster than pylint

    https://pypi.python.org/pypi/pyflakes

    flake8 is wrapper to pyflakes, performs PEP-8 style checking in addition to error checking
        http://flake8.pycqa.org/en/latest/index.html#quickstart

vulture

    checks for unused imports, variables, methods, classed ie "dead code"

    pip install vulture or conda install vulture

    https://pypi.python.org/pypi/vulture

Dynamic (run-time):

    cpde-coverage analysis

    useful when running unit tests to determine whether tests are executing all possible branches, loops, etc.

figleaf

http://darcs.idyll.org/~t/projects/figleaf/doc/
Checking for God objects and God methods:

(from Chapter 4 of "How to Make Mistakes in Python", Mike Pirnat)

    find . -name "*.py" -exec wc -l {} \; | sort -g -r
        for all Python source files, order by size
        anything over 1000 lines is worth investigating (as general rule of thumb)

    grep "^class " mybigmodule.py |wc -l
        counts the number of classes defined in mybigmodule.py

    grep "\sdef " mybigmodule.py |wc -l

        counts the number of methods defined within a class or other function (ie at some level of indentation) in mybigmodule.py

        try this if the above doesn't work: grep "def " mybigmodule.py |wc -l

    A high ratio of methods to classes warrants investigation (what constitutes a high ratio- 10:1, 5:1???)

