
## Meta Scripting of Points & Tags: 
User defined preprocessing of ptR arrays and tags

Additional meta-editors to be added which when submitted, can access ptR and tagR, perform some user defined operations, and then
replace values of ptR and tagR in the main svgR editor. 

An Example
* user defines code to implement a snap-to of a pt-matrix in the ptR list

Note: this would only be executed upon submitting while in the meta editor 

## Meta Scripting  for Compounds 

The goal is support using files containing ptR-Compounds  in a way similar to that of packages.
Upon loading the file, we want to automatically run an initialization
meta script to customize pointR  for use of the compounds contained in that file.

To provide:
- Ability for custom initialization of pointR for compounds
- Add insert commands to a popup menu for the editor source to insert a given compound
- Add ability to automatically insert necessary point-matrixes (or tag data.frames) when adding compound
  
