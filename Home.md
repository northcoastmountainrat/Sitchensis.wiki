# Instructions for using _SITCHENSIS_
This is a companion to the paper: "" (insert link here)  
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
|name|-|Name of tree component. Capital letter for trunks (e.g. M), unique hyphenated name for segments <br>(e.g. M-10, 10-11), unique numeric name for branches.|
|height|(m)|height above average ground level, taken from vertically hung fiberglass tape measure|
|diam|(cm)|diameter of trunk at a particular height, diameter of the base (proximal) or top (distal) end of a segment, or branch base past the branch collar. Always measure at natural constrictions to obtain a minimum diameter.|
|dist <br>(extension)|(m)|horizontal distance from reference to target. For trunks this is the distance from the center of the tree at average ground level or for a custom reference, for segments it is the distance from any reference (including a custom reference) to its base or top node. For branches it is the distance from branch base to branch top|
|azi|(&deg;)|Azimuth from reference to target relative to North. If using magnetic North, enter declination in the "declination" tab.|
|ref|-|name of the reference for calculating Cartesian coordinates from, can be name of trunk (e.g. M), a node (e.g. 5), or a custom reference (e.g. custRef). If a custom reference it must be defined in the "cust refs" tab and be spelled exactly as it is in the name column of "cust refs".|
|ref type|-|Specifies how distance was measured from reference to target. Options are "f2p","p2p","p2f",or "f2f". Use "f" if measured from or to the face of a tree component and "p" if measured from or to pith (center) of tree component|
|%dead|(%)|Visually estimated amount of dead. For trunks and segments this is % dead cambium. This only applies to branches outside the normal range of variability. Do not apply this to branches with naturally dead small branchlets, generally only is branch is especially sparse (>20% dead)|
|fuzz|(count)|Number of branchlets on trunk sections or segments. Branchelets are branches smaller in diameter than a predetermined cutoff for a given species, usually categorized in small (s_fuzz) and large (l_fuzz) classes.|

## "main trunk et al." tab
Main trunks are mapped using diameter wraps at different heights along the trunk. Each diameter wrap is associated with a height, diameter, distance, azimuth, reference, ref type, %dead, fuzz count, and notes. %dead and fuzz counts for the trunk section between the current diameter wrap and the one above it and entered on the current diameter-wrap row.  

For leaning trunks, data for distances and azimuths from a reference can be sparse, meaning that they need not all be filled in. _SITCHENSIS_ will interpolate distances and azimuths of rows missing these data. The top and bottom rows **MUST** have a distance and azimuth, if the don't the Process_Log file with record an error and the tree calculations will not complete.

Lastly, in the trunk data you may reference one portion of a trunk to another at a different height. To do this use "@" notation. For example, if I measure a trunk diameter at 70 m and want to reference its distance and azimuth relative to the trunk at 65 m I will enter "M@65" in the reference column for that row. 


