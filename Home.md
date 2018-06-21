# Using the tree data template and _SITCHENSIS_
This program is a companion to the paper: "" (insert link here)  

The following instructions describe how to use the Excel template for entering and error checking 3D tree crown mapping data in _SITCHENSIS_. The template is located in the "Templates" folder in this repository.

The instructions begin with a table of definitions for column headings common to all tabs in the template. It then goes through template tab-by-tab with new tables for tabs with specific column headings. Explanations of nuances in the process are also provided in each section.  

It may help to consult the included tree file called "MothershipClean.xlsx" in the SitchensisTest folder on this GitHub repository while reading these instructions. 

# Overview
Begin by entering field data into the template and save it as : "tree_name.xlsx". _SITCHENSIS_ can then read this file directly and calculate Cartesian coordinates for all locations in the tree. _SITCHENSIS_ creates a sub-directory within the source folder of the input tree file called "sitchensis_outputs" where it outputs error-screening and process-log text files, as well as the final calculated coordinates. Lastly, it outputs a 3D rendering of the tree in a browser window for visual error checking.  

[[https://github.com/northcoastmountainrat/Sitchensis/blob/master/images/ProcessFlow.png|alt=ProcessFlow]]

# How to run _SITCHENSIS_  
1. Follow the installation instructions in the README file in the Sitchensis repository
2. To run _SITCHENSIS_, open a command prompt and navigate to the directory where the tree input files reside
ex: `cd C:\tree_files`
3. On a PC type:
`python run_tree.py`
On Mac or Linux:
`pythonw run_tree.py`
4. Navigate to the tree file and click "open"
5. Once all tree files have been error checked, move the calculated output files to their own folder, navigate to the folder using the command prompt and enter:  
`python consolidateTreeFiles.py`
6. Final file is ready for input into the "CalculationTemplate.xlsx" file in the "Templates" folder of this repository

# Table of contents  
  * [Recommended workflow](#recommended-workflow)
  * [TreeTemplate file](#treetemplate-file)
  * [Main trunk](#main-trunk-et-al-tab)
  * [Segments](#segments-tab)
  * [Branches](#branches-tab)
  * [Custom references](#custom-refs-tab)
  * [Correcting declination](#declination-tab)

## [Recommended workflow](#table-of-contents)
The _SITCHENSIS_ workflow is iterative based on errors it catches, correction of errors by the user, and rerunning of the program. 
1. Enter data into a standardized Excel template for each tree then feed to the program.  
2. If errors in the data file do not allow _SITCHENSIS_ to complete, consult the log files and fix corresponding errors in the Excel file. Once major organizational data errors are rectified, _SITCHENSIS_ outputs a 3D tree rendering in a browser window. 
3. When the 3D tree renders, pan, zoom, and rotate in any direction as well as turn on or off the display of segments, branches, and their names to look for errors such as floating or inflated appendages. Correct corresponding errors in the Excel file.
4. Once all errors are corrected _SITCHENSIS_ outputs another Excel file with the final Cartesian coordinates along with all other columns necessary to calculate the final numbers for trunks, segments, and branches into the output folder. This file has the same name as the input file but with the current date appended. As an additional final step, _SITCHENSIS_ offers a function to consolidate all output tree files into a single file for calculating whole-tree numbers.
5. Enter the consolidated file into the calculation template located in the "Templates" folder of this repository and calculate whole-tree numbers. 

# [TreeTemplate file](#table-of-contents)
All measurements are made with precision of 0.1 in the units specified except for azimuth, slope, %dead, and any counts.

Table 1: Definitions of columns common to all tabs in the Excel data entry template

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

## ["main trunk et al." tab](#table-of-contents)
Main trunks are mapped using diameter wraps at different heights along the trunk. Each wrap is associated with a height, diameter, distance, azimuth, reference, ref type, %dead, fuzz count, and notes. %dead and fuzz counts are for the trunk section between the current diameter wrap and the one above it and entered on the lower or the two rows.  

For leaning trunks, data for distances and azimuths from a reference need not all be filled in. _SITCHENSIS_ will interpolate distances and azimuths of rows missing these data. The top and bottom rows **_MUST_** have a distance and azimuth, if they don't the "Process_Log.txt" file with record an error and the tree calculations will not complete.

Lastly, in the trunk data you may reference one portion of a trunk to another at a different height. To do this use "@" notation, which is: "trunk_name@height" with no spaces. For example, if referencing a trunk distance and azimuth at 70 m to trunk "M" at 65 m, enter "M@65" in the reference column for that row. 

## ["segments" tab](#table-of-contents)
Segments are essentially defined the same way as trunks, except that they include location data (height, distance, azimuth, reference, and ref type) for the proximal (**base**) and distal (**top**) portion of the segment. Segments are named by hyphenating their origin name and top node name (Table 2 and linked manuscript above). 

Another difference between trunks and segments is related to supplemental measurements and buttresses, which are addressed below the following table. Pay special attention to the 'name' and 'position' columns when dealing with these. 

Table 2: Some of the unique features of segment data  

|Column|Units|Description|
|:---:|:---:|:---| 
|position|-|For all segments this in 'base', if you enter one or more rows for a supplemental measurement or a buttress position will be either "mid" for supplemental rows or "butt" for buttress rows.|
|name|-|Hyphenated name based on base and top nodes. If from main trunks then name is: "trunk_name-node_name", if from a node then name is: "base node_name-top node_name", if from middle of a segment (i.e. a mid-segment segment) then name is: "origin segment_name-top node_name" (e.g. "M-1", "1-2","1-2-3")|
|O/E|-|Original or Epicormic. Distinguished the type of branch. Original branches are as old as the tree at that height and were produced by the apical meristem, epicormic branches are younger then the tree at that height and arise from the vascular cambium.|
|type|-|"B" for branch, "L" for limb, "T" for trunk. Type "B" are <45&deg; above horizontal, Type "T" are >45&deg; above horizontal, and Type "L" are type "B" giving rise to one or more type T segments.|
|base-|-|prefix refers to measurements to locate and size the **proximal** end of the segment. If the segment arises from its reference (e.g. M or a node) then "base azi" and "base dist" are 0|
|top-|-|prefix refers to measurements to locate the size and **distal** end of the segment.|
|midsegment dist|(m)|For mid-segment segments this is the **distance** to one of the ends of to segment of origin. For mid-segment segments from trunks (main or type "T" segments) you need not enter this, rather record only the height.|
|midsegment ref|-|For mid-segment segments this is the **name** to one of the ends of to segment of origin. For example for mid-segment segment "1-2-3" this can either be "1" or "2", for mid-segment segment "M-1-4" this can either be "M" or "1". For mid-segment segments from trunks (main or type "T" segments) you need not enter this, rather, record only the height.|

### Segment references
Segment bases and tops are typically referenced to the main trunk ("M") and _SITCHENSIS_ calculates the position and radius of the main trunk at the height of the base or top. Segments can also be referenced to node names, custom reference names, or to particular heights along the main trunk.  

Table 3: Options for referencing bases or tops of segments  

|reference|example|notes|
|:---:|:---:|:---|
|main trunk|"M"|references main trunk at same height as segment base or top|
|top of main trunk|"Mtop"|references main trunk at highest location, useful for referencing type "T" segments to a snapped off main trunk below.|
|main trunk at a particular height|"M@54.6"|references main trunk at a specific height|
|another type "T" segment|segment name such as: "1-2"|For mid-segment segments its best to reference the base to the segment of origin, in this case base distance and azimuth are 0 and base ref type is "f2p"|
|a type "B" or "L" segment|segment name such as: "M-10" or "10-11"|For mid-segment segments its best to reference the base to the segment of origin, in this case base distance and azimuth are 0 and base ref type is "p2p"|
|a node|"5"|the reference node name|
|custom|"tape"|exact name of custom reference from cust ref tab|

**_Important note about mid-segment segments:_**  
* For mid-segment segments from trunks (main trunk or type "T" segments): record the height of the base and use correct naming (Table 2)
* For mid-segment segments from type "B" or "L" segments: record the mid-segment dist and ref, record base height as 'calc' and leave azi blank

**_Pro-tip!_**
* Enter "from top" or "from bottom" in the notes if a segment is attached to the upper or lower surface of a segment or node, and _SITCHENSIS_ will calculate the vertical offset for you. 

### Supplemental measurements and buttressing
Segment nodes are designed to represent changes in direction or diameter resulting from a event in the tree's life such as a broken and healed appendage. Sometimes segment ends are far apart and there is a lot of curve or taper between ends. To accurately capture the segment structure we take supplemental measurements along it. Like segments, these receive height, diameter, dist, azimuth, ref, and ref type. Buttresses are sometimes present below large appendages and are modeled as an inverted cone from the segment base down to a specified height on the trunk it arises from. Both are entered as an additional row as demonstrated below: 

1. Data showing original segment, 2 supplemental measurements, and buttress note.  
[[https://github.com/northcoastmountainrat/Sitchensis/blob/master/images/original_data.png|alt=Original Data]]
[[https://github.com/northcoastmountainrat/Sitchensis/blob/master/images/supp_data.png|alt=Supplemental Data]]

2. Splitting segment at location of supplemental measurements and adding buttress row based on note. Note the "position" and "name" change for the buttress.  
[[https://github.com/northcoastmountainrat/Sitchensis/blob/master/images/split_row.png|alt=Original Data]]

3. Adding info to necessary locations. Note the "position" changes to "mid" for supplemental rows while the segment name stays the same. 
[[https://github.com/northcoastmountainrat/Sitchensis/blob/master/images/Fill_in.png|alt=Original Data]]

## ["branches" tab](#table-of-contents)
Branch bases are located by specifying their origin on the tree. The origin in simply the name of the trunk, segment, or node they arise from. To top is located by specifying the horizontal distance (HD), azimuth, and slope.  

**_Midsegment branches_** are similar to mid-segment segments:  
* those from trunks (main trunk or type "T" segments): record the height of the base and use name of trunk as origin
* those from type "B" or "L" segments: record the mid-segment dist and ref, record base height as 'calc' and make origin azi the same as centroid azi.  

|Column|Units|Description|
|:---:|:---:|:---|
|name|-|unique number for each branch|
|origin|-|name of trunk, segment, or node branch arises from. For example, branches from the main trunk, from the middle of segment "1-2", and from the node "2" have origins of "M", "1-2", and "2" respectively|
|O/E|-|Original or Epicormic. Distinguished the type of branch. Original branches are as old as the tree at that height and were produced by the apical meristem, epicormic branches are younger then the tree at that height and arise from the vascular cambium.|
|L/D|-|Live or dead, use "L" or "D"|
|orig azi|(&deg;)|for branches from a trunk this is azimuth from trunk center to branch base on circumference of trunk, otherwise it is the same as cent azi|
|cent azi|(&deg;)|azimuth from branch base to centroid of foliage mass|
|HD|(m)|horizontal distance from branch base to branch tip|
|path length|(m)|length of branch axis greater than a species-specific cutoff diameter|
|slope|(&deg;)|slope from branch base to centroid of foliage mass|
|VD|(m)|for steeply-sloped branches (>45&deg;) measuring a vertical offset of branch foliage mass to branch base is more accurate than slope|
|top diam|(cm)|broken and dead branches have a top diameter|
|midsegment dist|(m)|For branches from a Type "L" or "B" segment, this is the **distance** to one of the segment ends.|
|midsegment ref|-|For branches from a Type "L" or "B" segment, this is the **distance** to one of the segment ends. For a mid-segment branch from segment "1-2" this can either be "1" or "2", for a mid-segment branch from mid-segment segment "1-2-3" this can either be "1-2" or "3".|  

**_Pro-tip!_**
* Enter "from top" or "from bottom" in the notes if a branch is attached to the upper or lower surface of a segment or node, and _SITCHENSIS_ will calculate the vertical offset for you. 

## ["custom refs" tab](#table-of-contents)
Custom references allow you to more easily map trunk lean or refer to a more convenient alternate location. In spreading trees it is sometimes useful to use a prism set in the tree as a reference and measuring distances and azimuths relative to it instead of other segment nodes. _SITCHENSIS_ will use the information on this tab to compute the x,y coordinates of the custom reference so it can be used for calculating trunk and segment locations. 

This tab is potentially confusing because the reference also needs a reference. Pay close attention to the column definitions below.  

|name|-|name of reference can be any character string but must be spelled and capitalized exactly as entered on this tab when referencing it on the main trunk or branch tabs. e.g. "Prism1", "vertTape"|
|:---:|:---:|:---|
|diam|(cm)|diameter of the _ custom reference_, usually zero because the reference is a point (prism) or line (vertical tape measure).|
|dist|(m)|distance of the custom reference to its reference|
|azi|(&deg;)|azimuth from the custom reference's reference to the custom reference (target)|
|ref|-|name of reference for custom reference, this is usually the trunk center at average ground level with coordinates (0,0)|
|ref diam|(cm)|diameter of reference for custom reference, added to distance measurement if distance was to the face of the reference rather than the center, as in the case of a reference to the main trunk at ground level.|
|ref type|-|Specifies how distance was measured from reference to custom reference. Options are "f2p","p2p","p2f",or "f2f". Use "f" if measured from or to the face of the trunk or custom reference, and use "p" if measured from or to pith (center) of tree component or reference|
|ref x|(m)|The x-coordinate of the reference for the custom reference, if referencing to the tree center at ground level this is 0|
|ref y|(m)|The y-coordinate of the reference for the custom reference, if referencing to the tree center at ground level this is 0|

## ["declination" tab](#table-of-contents)
We recommend to _never_ set compass declination to avoid confusion when you forget to reset declination between sites or to have different teams with a different declination on their compasses. It is trivial to find the declination of the site at the time it was visited on the [internet](https://www.ngdc.noaa.gov/geomag-web/#declination). You can then enter the declination on this tab and _SITCHENSIS_ will automatically add this to the azimuths taken in the field.  

If you did set compass declination in the field then either leave this tab blank or enter zero for "declination".

|Column|Units|Description|
|:---:|:---:|:---|
|easting|(m)|UTM easting value, not used be _SITCHENSIS_ only for your records|
|northing|(m)|UTM northing value, not used be _SITCHENSIS_ only for your records|
|long|(decimal degrees)|longitude, not used be _SITCHENSIS_ only for your records|
|lat|(decimal degrees)|latitude, not used be _SITCHENSIS_ only for your records|
|date|-|date used to calculate declination at long and lat, not used be _SITCHENSIS_ only for your records|
|declination|(&deg;)|value to add to all azimuth meausrements, because _SITCHENSIS_ simply adds this, it is on the user to correctly specify the sign|

## ["footprint" tab](#table-of-contents)
This information is not used by _SITCHENSIS_ but is provided for completeness. The lower diameters on the main trunk for heavily buttressed trees should be augmented to to reflect their true cross-sectional area. This process is described in the paper linked at the top of the page. In short, you calculate a functional diameter based on the diameter of a circle with the same cross-sectional area of the trunk at a given height. These columns are a place to document this correction. This tab will have the original diameter wraps, while the main trunk tab will contain only the corrected diameters. 
