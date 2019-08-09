
# Raw Developer notes

**Summary of code changes for the initial port of the METplus code base from Python 2 to Python 3.**

https://portingguide.readthedocs.io/en/latest/index.html <br>
https://python-future.org <br>
http://python3porting.com/2to3.html

[Python 2 to Python 3 Cheat Sheet](http://python-future.org/compatible_idioms.html)

TESTED Python 3.6.0, METplus 2.2, MET 8.1

-----------------------
<pre>
convert all Regex patterns to raw strings ... 

Noticed Deprecation Warning when running py tests FIRST time with all __pycache__ dirs removed ...
If you run pytest again ... there are no warnings.

/home/jfrimel/METplus/ush/met_util.py:563
  /home/jfrimel/METplus/ush/met_util.py:563: DeprecationWarning: invalid escape sequence \A
    if not re.match('(?i)\A(?:(%+[a-z])+)\Z', log_timestamp_template):
</pre>
------------------------
<pre>
Search for sys.stderr and sys.stdout print statements ....
verified doxygen output.

https://docs.python.org/3.0/whatsnew/3.0.html

print >>sys.stderr, 'Found %s in self'%(section,)
Old: print >>sys.stderr, "fatal error"

New: print("fatal error", file=sys.stderr)
print('Found %s in self'%(section,), file=sys.stderr)
</pre>
------------------------
<pre>
config.py
import configparser  - May have to review after syncing up
                       with latest produtil. Conf2JSON class
                       namespace
ConfigParser objet strict and inline_comment_prefixes=(';',) 
keyword args, keeps conf file backward compatability behavior
</pre>
-----------------------------
<pre>
Search for numbers starting with 0, ie. 02

In Python 2, a number starting with 0 is interpreted as
an octal number, often leading to confusion for those not
familiar with C integer literal notations.
In Python 3, you cannot start a number with 0 at all.

Search for numbers begining with 0
</pre>
------------------------
<pre>
b'  bytestrings  -> b  remove bytstrings,       grep -r \b\' * or \b\"

iteritems  -> items

xrange  -> range

mode=0 -> mode=0o0

permmask=0 -> permmask=0o0

basestring -> str

/ -> //   (If intended integer (floor) division)

StandardError -> Exception

StringIO -> from io import StringIO and change namespace reference
    SrtingIO.StringIO() -> StringIO()
</pre>
-------------------------
<pre>
Review exception calls ie.
-        except hwrf.exceptions.NotInTimespan,KeyError:
+        except hwrf.exceptions.NotInTimespan as KeyError:
</pre>
-------------------------
<pre>
Review StandardError being replaced by Exception (in mpi_impl/__init__.py)
</pre>
---------------------------
<pre>
This only applied to csv files ie. import csv

(mypy360) jfrimel@eyewall:~/METplus$ grep -r import * | grep csv
internal_tests/pytests/tc_pairs/test_tc_pairs_wrapper.py:import csv
ush/make_plots_wrapper.py:import csv
ush/met_util.py:from csv import reader
ush/tc_pairs_wrapper.py:import csv
ush/stat_analysis_wrapper.py:import csv

-        out_file = open(out_csvfile, "wb")
+        out_file = open(out_csvfile, "w", newline='')
-        with open(in_csvfile) as csvfile:
+        with open(in_csvfile, newline='') as csvfile:
</pre>
---------------------------------
<pre>
cmp  and __cmp__
Review numerics.py  and datastore.py (Sam ?)
We are not makeing datastore calls so I think
we are ok but __cmp__ should be ported in datastore.py
Also, what about additonal cmp call in __call__ in numerics.dy
maybe add a def cmp function or another lambda ?.

ALSO produtil/testing/parse.py is using the cmp and __cmp__
</pre>
-----------------------
<pre>
convert all Regex patterns to raw strings ...

Noticed Deprecation Warning when running py tests FIRST time with all __pycache__ dirs removed ...
If you run pytest again ... there are no warnings.

/home/jfrimel/METplus/ush/met_util.py:563
  /home/jfrimel/METplus/ush/met_util.py:563: DeprecationWarning: invalid escape sequence \A
    if not re.match('(?i)\A(?:(%+[a-z])+)\Z', log_timestamp_template):

'\\nRevision: (\d+)\\n'
Python 3 interprets string literals as Unicode strings, and therefore your \d is treated as an escaped Unicode character.

Declare your RegEx pattern as a raw string instead by prepending r, as below:

This also means you can drop the escapes for \n , like so, 
since these will just be parsed as newline characters by re.

r'\nRevision: (\d+)\n'

</pre>

------------------------
# Regarding Unit Tests ...
<pre>
# Removed fixture for Python 3
#Fixture "metplus_config" called directly. Fixtures are not meant to be called directly,
#but are created automatically when test functions request them as parameters.
#See https://docs.pytest.org/en/latest/fixture.html for more information about fixtures, and
#https://docs.pytest.org/en/latest/deprecations.html#calling-fixtures-directly about how to update your code.
</pre>