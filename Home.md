# Instructions for using _SITCHENSIS_
This set of instructions will begin with a table of definitions for column headings common to all tabs. It then goes through the Excel template tab-by-tab with a new table in each section for column headings specific to that tab. Short explanations are also provided when necessary. 

# Overview
Enter field data into this template and save it as : "tree_name.xlsx". _SITCHENSIS_ can then read this file directly, calculate Cartesian coordinates for all locations in the tree. _SITCHENSIS_ creates a sub-directory called "sitchensis_outputs" where it outputs an error-screening file, a process log file, and the final calculated coordinates. 

## Recommended workflow
The Sitchensis workflow is iterative based on errors it catches, correction of errors by the user, and rerunning of the program. 
1. Enter data into a standardized template for each tree then feed to the program. From a command prompt type:  
`python RunTree.py`
2. If errors in the data file do not allow Sitchensis to complete, consult the log files. Fix errors in the excel file. Once major organizational data errors are rectified, Sitchensis outputs a 3D tree rendering in a browser window. 
3. When the 3D tree renders, pan, zoom, and rotate the tree in any direction as well as turn on or off the display of segments, branches, and their names to look for errors such as floating or inflated appendages. Correct any errors in the input file.
4. Once all errors are corrected _SITCHENSIS_ outputs an excel file with the final Cartesian coordinates along with all other columns necessary to calculate the final numbers for trunks, segments, and branches into the output folder. This file has the same name as the input file but with the current date appended. As an additional final step, _SITCHENSIS_ offers a function to consolidate all output tree files into a single file for calculating whole-tree numbers.
5. Enter the consolidated file into the calculation template and calculate whole-tree numbers. 

# TreeTemplate file
All measurements are made with precision of 0.1 in the units specified. 

|Column|Units|Description|
|:---:|:---:|:---|
|name|-|Name of tree component. Capital letter for trunks (e.g. M), unique hyphenated name for segments <br>(e.g. M-10, 10-11), unique numeric name for branches|
|height|(m)|height above average ground level, taken from vertically hung fiberglass tape measure|
|diam|(cm)|diameter of trunk at a particular height, diameter of the base (proximal) or top (distal) end of a segment, or branch base past the branch collar. Always measure at natural constrictions to obtain a minimum diameter.|
|dist <br>(extension)|(m)|horizontal distance from reference to target. For trunks this is the distance from the center of the tree at average ground level or for a custom reference, for segments it is the distance from any reference (including a custom reference) to its base or top node. For branches it is the distance from branch base to branch top|
||||




