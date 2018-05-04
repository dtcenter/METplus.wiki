:information_source: Obtained via:  
$ cat METplus/parm/metplus_config/*.conf METplus/parm/use_cases/*/*.conf METplus/parm/use_cases/*/*/*.conf > allopts.conf  
$ grep = allopts.conf | grep -v # | sort | uniq > uniqueopts.conf

:information_source: General format (can copy this Markdown to add a new config when in "Markdown" Edit mode):  
**CONFIG_NAME_HERE**   
Some description here.  

_**Used by:**_  Is this used by MET only, MET+ only, or both?    
_**Family:**_  Which family? [dir], [config], [filename_templates], etc...  
_**Default:**_  If it makes sense to include a default value (or value shipped in a release), do it here
***

#### Table of Contents
[A](#a)
[B](#b)
[C](#c)
[D](#d)
[E](#e)
[F](#f)
[G](#g)
[H](#h)
[I](#i)
[J](#j)
[K](#k)
[L](#l)
[M](#m)
[N](#n)
[O](#o)
[P](#p)
[Q](#w)
[R](#r)
[S](#s)
[T](#t)
[U](#u)
[V](#v)
[W](#w)
[X](#x)
[Y](#y)
[Z](#z)

# A
**ADECK_FILE_PREFIX**   
Used in XXX to control XXX  

_**Used by:**_ MET only  
_**Family:**_ [dir]  
_**Default:**_ amlq  
***
**ANLY_ASCII_REGEX_INIT**  
Controls the regular expression used to parse the analysis initialization times . I am making this really long description to see what happens when we have multiple lines of text. It should wrap automatically, but by making this so long we should be able to tell.  
 
_**Used by:**_ MET+ only   
_**Family:**_ [dir]  
_**Default:**_ ANLY_ASCII_FILE.*
***
**ANLY_ASCII_REGEX_LEAD**   
Controls the regular expression used to parse the analysis initialization times . I am making this really long description to see what happens when we have multiple lines of text. It should wrap automatically, but by making this so long we should be able to tell.  
   
_**Used by:**_ MET only  
_**Family:**_ [dir]  
_**Default:**_ ANLY_ASCII_FILE.*
***
ANLY_NC_TILE_REGEX  
ANLY_TILE_PREFIX  
ANLY_TILE_REGEX

# B
# C
**CIRCLE_MARKER_SIZE**   
Some description here.  

_**Used by:**_  Is this used by MET only, MET+ only, or both?    
_**Family:**_  Which family? [dir], [config], [filename_templates], etc...  
_**Default:**_  If it makes sense to include a default value (or value shipped in a release), do it here
***
# D
# E
# F
# G
# H
# I
# J
# K
# L
# M
# N
# O
# P
# Q
# R
# S
# T
# U
# V
# W
# X
# Y
# Z