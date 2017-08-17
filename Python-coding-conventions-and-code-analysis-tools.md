## NCEP Coding Standards
* [NCEP Coding Standards (PDF)](https://github.com/NCAR/METplus/blob/master/doc/NCEP_Coding_Standards.pdf)
* Based on [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)

## Python Coding Conventions

[PEP-8 ](https://www.python.org/dev/peps/pep-0008/) Style Guide

Checking for PEP-8 style:

 *run command: `pep8 source-code-to-analyze`

Python code analysis tools

* currently installed in virtual environment on 'eyewall'

### Static:
**pylint**

  * `pip install pylint` or `conda install pylint`

  * [pylint.org](https://www.pylint.org/)
  * checks for code errors

  * `pylint pep8 code-to-analyze` will check for errors as well as PEP-8 style code 

**pyflakes**

  * `pip install pyflakes` or `conda install pyflakes `

  * parses code rather than importing code, therefore OK to use on modules with side-effects

  * checks for code errors

  * faster than pylint

  * [https://pypi.python.org/pypi/pyflakes](https://pypi.python.org/pypi/pyflakes)

  * **flake8** is wrapper to pyflakes, performs PEP-8 style checking in addition to error checking

      * [http://flake8.pycqa.org/en/latest/index.html#quickstart](http://flake8.pycqa.org/en/latest/index.html#quickstart)

**vulture**

  * checks for unused imports, variables, methods, classed ie "dead code"

  * `pip install vulture` or `conda install vulture`

  * [https://pypi.python.org/pypi/vulture](https://pypi.python.org/pypi/vulture)

### Dynamic (run-time):
* cpde-coverage analysis

* useful when running unit tests to determine whether tests are executing all possible branches, loops, etc.

 **figleaf**

http://darcs.idyll.org/~t/projects/figleaf/doc/

## Checking for God objects and God methods:
(from Chapter 4 of "How to Make Mistakes in Python", Mike Pirnat)

* `find . -name "*.py" -exec wc -l {} \; | sort -g -r`
    * for all Python source files, order by size
    * anything over 1000 lines is worth investigating (as general rule of thumb) 

* `grep "^class " mybigmodule.py |wc -l`
    * counts the number of classes defined in _mybigmodule.py_ 
   

* `grep "\sdef " mybigmodule.py |wc -l`
    * counts the number of methods defined within a class or other function (ie at some level of indentation) in
      _mybigmodule.py_ 

    * try this if the above doesn't work: `grep "def " mybigmodule.py |wc -l`  

  
* A high ratio of methods to classes warrants investigation (what constitutes a high ratio- 10:1, 5:1???)