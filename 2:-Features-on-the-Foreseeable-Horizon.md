
## Meta Scripting of Points & Tags: 
User defined preprocessing of ptR arrays and tags. Note pointR currently as a dummy menu item under tools called, pointFiltering.  The pointFilter would allow to preprocess the ptR variables prior to insertion into the editor.
This could allow for exotic versions of snap to, or possibly a take one set of pts p and set q to be an transformed copy of p. This might be useful in translating between coordinate systems.

### To Implement 
This require additional editors, for editing the meta scripts. 
The meta scripts 

- will be (conditionally?) invoked for any commit of the svgR
- will be (conditionally?) invoked for any point edit of the svgR
- will be able to access and edit both ptR and tagR prior to inserting into the svgR editor 

An Example
-  user defines code to implement a snap-to of a pt-matrix in the ptR list

#### Note on Conditionality: 

-   only executed upon submitting while in the meta script editor? 
-   execute on an commit/point edit of svgR
-   execute triggered by menu

## Meta Scripting  for Compounds 

The goal is support using files containing ptR-Compounds  in a way similar to that of packages.
Upon loading the file, we want to automatically run an initialization
meta script to customize pointR  for use of the compounds contained in that file.

To provide:
- Ability for custom initialization of pointR for compounds
- Add insert commands to a popup menu for the editor source to insert a given compound
- Add ability to automatically insert necessary point-matrixes (or tag data.frames) when adding compound
  
