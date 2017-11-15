## Add a Shiny Input Control Generator.

It shouldn't be too hard to write a turn key input control generator based on the svgR that would require minimal to none javascript coding on the user's part.

## Step through source while rendering.

Allow the user to step through the code, to observe the sequence of rendering events as they occur.
Of course, since to render, one return from the svgR call, this is not simple a debug or browser call, To implement this one needs to remove the remaining portions of the R call or the remaing portions of the SVG tree
and then execute. 

## Meta Scripting of Points & Tags: 

Now we have already discussed *Point Filtering* ore *Point Preprocessing* which is to occur whenever there is a mouse click to update a given point. But we might also want to process points only when requesed. i.e. conditional processing. 

An Example
-  user defines code to implement a snap-to the average x coordinate of a set of points, but only after all points are layed out


## Meta Scripting  for Compounds 

The goal is support using files containing ptR-Compounds  in a way similar to that of packages.
Upon loading the file, we want to automatically run an initialization
meta script to customize pointR  for use of the compounds contained in that file.

To provide:
- Ability for custom initialization of pointR for compounds
- Add insert commands to a popup menu for the editor source to insert a given compound
- Add ability to automatically insert necessary point-matrices (or tag data.frames) when adding compound
  
