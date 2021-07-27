## Coding standards:

* NCEP coding standards

    * based on Google Python coding standards

        * Google Python Style Guide:  https://google.github.io/styleguide/pyguide.html

    * version 2016a found in METplus Github repository:

        * clone the repository at https://github.com/dtcenter/METplus

        * NCEP_Coding_Standards.pdf is found under the METplus/doc directory

* NCO WCOSS Implementation Standards for directory structure:

    * http://www.nco.ncep.noaa.gov/idsb/implementation_standards/

* Adhere to **PEP8** for codestyle

    * https://www.python.org/dev/peps/pep-0008
  
    * for line length, variable and class names, etc.

    * use _pycodestyle_ to verify 

*  Document code with docstrings

## Best Practices:

* If developing without using an IDE (ie you are using a text editor), run _pycodestyle_ to ensure PEP8 is being followed

*  _pylint_ is run on contributed code to ensure "clean coding" practices are followed 

* create relevant tests using _pytest_ framework: https://pytest.org

* commit any tests to the METplus repository

 