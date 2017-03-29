# Background:
Assisting Xinxia, Brian Colle's graduate student in comparing our output with theirs. Xinxia has data in two files: cyc-new.dat and model.dat.  We need to convert our MET track files to the same format so Xinxia can begin comparing the output from METplus and their application.  

## Explanation of cyc-new.dat format

**SBU**    
                        
Column1: Track number           Cyclone number

Column2: Time step              Forecast lead (hh)

Column3: Grid X position        Adeck longitude

Column4: Grid Y position        Adeck latitude

Column5: Center pressure        Adeck MSLP (Min Sea Level Pressure)


**replace with corresponding MET tc pairs data**

Column1: Cyclone number 

Column2: Forecast lead (hh)

Column3: Adeck longitude

Column4: Adeck latitude

Column5: Adeck MSLP (Min Sea Level Pressure)



**cyc-new.dat (from Xinixa):**      
                        
        2    1   174   82   100362.55
        2    2   177   82   100461.25
        2    3   183   82   100595.95
        2    4   188   83   100647.48
        2    5   192   85   100701.07
        2    6   195   87   100685.95
        2    7   197   89   100754.43
        3    1   213   96   100893.55
        3    2   218   98   100622.75
        3    3   235  101   100124.95
        3    4   244  103    99776.85
        3    5   253  104    99529.07
        3    6   263  103    99268.20
        3    7   273   99    99239.43
       12   15   235   93   100304.42
       12   16   243   90   100207.53
       12   17   252   87   100416.48
       12   18   262   83   100400.18
       12   19   271   79   100461.17
       29    4   275   69    97610.10
       29    5   273   69    97924.70
       29    6   273   69    98184.20
       29    7   273   69    98555.80
       29    8   274   69    98869.95
       29    9   276   69    99242.30
       29   17   274   58    99833.67
       29   18   273   58    99808.80
       29   19   273   58    99969.61
       29   20   272   59    99921.11
       29   21   278   62   100151.81
       29   25   278   63   100640.48
       33   35   215   54    97649.95
       33   36   221   57    98011.55
       33   37   231   58    98485.88
       33   38   243   57    98442.31
       33   39   246   58    98947.40
       33   40   249   58    99422.20
       33   41   251   59    99965.12
       35   14   212  128   100420.16
       35   15   218  118   100449.42
       35   16   222  116   100261.91
       35   17   224  104   100109.11
       42   18   228  103    99978.43
       42   19   231  100    99970.98
       42   20   236   98    99794.11
       42   21   241   95    99794.38
       42   22   240   93    99704.88
       42   23   242   92    99853.00
       42   24   246   91    99707.32

## Explanation of model.dat 

**SBU**                          

column1: Time step                           

column2: Fcst Cyclone track number            

column3: Obs Cyclone track number             

column4: Center pressure bias                

**replace with these corresponding values from MET tc-pairs**

column1:  Fcst lead (hh)

column2:  Cyclone#          *Col 1 and 2: these are the same in tc-pairs output

column3:  Cyclone#

column4: Adeck MSLP - Bdeck MSLP

**model.dat(from Xinxia):**

          1      2      2     40.23

          2      2      2    203.06

          3      2      2    280.45

          4      2      2    317.23

          5      2      2    114.76

          6      2      2     38.70

          7      2      2    476.37

          1      3      3     97.86

          2      3      3    125.06

          3      3      3     29.20

          4      3      3    367.73

          5      3      3    589.63

          6      3      3    822.32

          7      3      3    890.87

         18     42     12   -722.19

         19     42     12   -910.77

         20     42     12   -909.77

         21     42     12  -1093.00

         21     42     15  -1007.30

# Description of Work:

Created a script, tc2cyclone_relative.py to take the tc-pairs output (from running METplus) and created the cyclone-new.dat and model.dat files based on the above criteria.  Files are grouped into subdirectories based on their corresponding YYYYMMDD.  Added the following to the constants_pdef.py file (preferably towards the end of the file):

    #
    #     SBU CONVERSION
    #

    SBU_OUTPUT_DIR =  os.path.join(OUTPUT_BASE,'cyclone_relative')

Indicate where you wish to store the YYYYMMDD directories, each with their corresponding cyc-new.dat and model.dat files.

## Executing the script

Copy to METplus ush/ sub-directory

chmod to allow execution privileges

run via master_met_plus.py by updating PROCESS_LIST in parm/constants_pdef.py