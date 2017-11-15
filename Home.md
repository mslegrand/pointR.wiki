Welcome to the pointR wiki!

#An Introduction to pointR
pointR is envisioned as a bridge between a programming editor and a  paint-program.  
It is still in the infancy stage and has lots of room for improvement. 

### Brief Developmental history

1. The earliest version of pointR simply rendered points, and allowed them to be referenced as needed
2. Transforms are added, to allow repositioning of objects. The downside is that this was done using
3. The *transform=matrix*, which does not support animation.
4. Tagging is introduced via tagR. Tagging of points presented a way break a matrix of points up intopieces and iterate through those pieces
5. Implemented adding values to the data.frames in tagR. This allowed for assigning attributes to sets of tagged points. Of course, not just attributes are possible. For example, each tagged set might be assigned a shape to be implement during the iteration through the tagged matrix.
6. Implemented implemented  translating of a set of points defined by a tagged index.
7. Implemented cloning of a set of points defined by a tag index. 
8. Implemented the deletion of a set of points defined by a tag index
9. Implemented reshuffling the order of the tagged points. One use of this is to change the z-order of the presentation.
10. Add some fileio (using svDialogs) and editor options.
11. Refactored to use shiny modules
12. Added warning and error messages to the ace editor. This was done using a custom peg parser in javascript.
13. Added user snippets input loading. (sans any snippet editor)
14. Added custom completions of svgR code. (requires parser)
15. Added custom undo-manager. (Required to enable undos past last commit.)
16. Refactor virtually everything so that instead of the source being maintained on the server, it is maintainded by ace (consistent with the custom undo manager)
17. Added support for running/rendering
  a. svgR files without any ptR definitions. 
  b. r plain R files
18. - previously pointR only accepted svgR files with a list of point definitions (ptR)
19. Replaced svDialogs with shinyFiles.


### Future development goals

#### Add a Shiny Input Control Generator.

It shouldn't be too hard to write a turn key input control generator based on the svgR that would require minimal to none javascript coding on the user's part.

#### Step through source while rendering.

Allow the user to step through the code, to observe the sequence of rendering events as they occur.
Of course, since to render, one return from the svgR call, this is not simple a debug or browser call, To implement this one needs to remove the remaining portions of the R call or the remaing portions of the SVG tree
and then execute. 


#### Point Filtering (aka. Reprocessing or Transfer)
 
A framework for the user to processing points prior to being inserted into the source code. There 2 possible sources for the points to be processed.

1.  Points returned from a mouse click.
 
Use cases for this include.
* custom snapping to a grid
* custom snapping to a line or curve
* creating guides
* generating a reflected set of points (through a given axis or radially through a point)
* coordinate conversions (?)


2.  Points associated with another source (editor window?) 

This remains to be explored.
      


#### Multiple Editor windows

Implement multiple editor windows. 

    + Allow different ptR-windows to share points.
    + Edit pure R code
    + Edit snippets
    + Edit *point Transfer functions*.


#### Migrate from using ptR, tagR to using tibbles.

The seperation of data for a varaible x  into a ptR$x , tagR$x is an invitation to creating confusion and chaos as projects and code-base increase in size. We can combine both into a tibble by including the points
as column in the tibble (list of matrices).

- advantages
  * less likely to create name clashes, having missing data,
  * a more uniform approach
  * possible layout of data using tribble format
  * straight forward extraction of points of a tagged group (something like: ptR$x[[row,ptCol]])
- disadvantages
  * adding to the number of keystokes to address a single point.
  * extra overhead when there are no tags (that is ptR$x becomes something like ptR$x$ptCol)
  
We can, of course, drop the ptR, (i.e x instead of ptR$x) if we require the user to select the  tibbles to be
edited. But then, when we save the source code, we also need to save the editable tibbles. Keep in mind, that
the source code itself, should be able to run (generate the graphics) withour residing inside of the pointR  app, so we probably want to save any pointR specific info in a seperate file. That file could a ptRproj file that would include the configs + names of the source file (analogous to an RStudio proj).




#### A Framework to add  Custom Controls to poinR.

- A framework to add custom controls which implement compounds. One vision is a framework where
    + A user defines a **shiny module** to implement a given **compound**
    + Another user click on a menu choice to select that module for that compound from directory
    + The module is loaded, registered, adds a menu item  describing itself
    + When click on that menu item, 
         + points used to define that compound are given a name and added to ptR
         + code representing a call to that compound using the above points is generated at the cursor position
         + The points for that compound are automatically displayed in the graphics ares.
         + The user adjusts the points as desired.

One example would be a rectangle compound defined by two corner points. This could form the background of a plot. Other examples might be a tiles, annotations, labels, and even plots

- Main points of **ptR Modules**:
    + ***ptR Modules*** are custom controls be built using ***shiny modules***
    + The ***ptR-Modules*** will be loadable and when loaded added to a menu
    + ***ptR-Modules will form the critical link for creating a drag&drop-like construction of plots***

 

Feel free to suggest, comment/and or contribute. 