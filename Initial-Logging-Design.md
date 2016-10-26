Logging by leveraging Python logging:

Log output currently has the following format (subject to change):

 

 UTC Date and time | Type | [file: function] | Message

where Type = INFO, DEBUG, WARNING, or  ERROR

 

example:

INFO | Wed Jul 20 23:12:17 2016 UTC | [extract_tiles.py:main] | Inside main

 

To achieve this, define the log level, log dir and log filename in your corresponding module's parameter file:

 
    #
    # Logging
    #
    #Levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
    LOG_LEVEL = "DEBUG"
    LOG_DIR = "/d1/minnawin/SBU_out/logs"
    LOG_FILENAME = "extract_tiles.log"

 

The log level will determine what level logging will take place.  DEBUG is the most verbose and ERROR is the least.  If you set your log level to WARNING and your code contains DEBUG messages, only INFO, WARNING and ERROR messages will be logged.

The log directory is the location where you want to save your log files.

 

In your corresponding module do the following:
    import util
    get a logger via:
        my_logger = util.getLogger(p)
        p is the ConfigMaster
        log your information: my_logger.info("useful log message goes here...")


    import logging
    retrieve the logging parameters from your module's corresponding param file
    retrieve the current filename and function via:

 
    this_filename = sys._getframe().f_code.co_filename
    this_function = sys._getframe().f_code.co_name

 

    check if the logging directory exists and create it if it doesn't
    set the formatter for the log file output: <formatter name> = logging.Formatter('%(asctime)s | %(message)s')
    convert the time to GMTime: logging.Formatter.converter = time.gmtime
    set the log level via logger.setLevel(<log level>)
    (optional): for fine tuning, you can set a different log level for the file handler via  <file handler name>.setLevel(<a different log level>)  *this exists because you can have multiple handlers for a given log- a stream handler, file handler, etc. and
    you might not necessarily want the same level of logging as the logger.
    get the logger via <log_handle_name> = logging.getLogger(<log path and filename>)
    create a file handler via <file handler name> = logging.FileHandler(<log path and filename>, mode='a')  *mode = a to append to the current log
    attach the file handler to the logger via: logger.addHandler(<file handler name>)

    to log, simply create the message by invoking the appropriate function (logger.info(), logger.debug(), logger.warning(), logger.error(),etc.):
                  

     
    logger.info("INFO | [" + this_filename + " + this_function + "]" + " | Inside main")

     


    which will product the following output in the log file:

               2016-07-21 00:10:35,426 : INFO |  [extract_tiles.py:main] | Inside main

 

 

Question:

Is there finer granularity with respect to verbosity?  For instance, in the MET code, there are different debug levels, indicated by DEBUG #, where a larger # indicates more information/verbosity.

Yes- we can customize the logging (see bottom of this documentation for Python 3.x: https://docs.python.org/3/howto/logging.html#custom-levels )