Welcome to the pointR wiki!

#An Introduction to pointR
pointR is envisioned as a bridge between a programming editor and a  paint-program.  
It is still in the infancy stage and has lots of room for improvement. 

### A development history
- The earliest version of pointR simply render points, and allowed them to be referenced as needed
- Next transforms was added, to allow reposition of objects. The downside is that this was done using
the *transform=matrix*, which does not support animation.
- Next tagging was introduced via tagR. Tagging of points presented a way break a matrix of points up into
pieces and iterate through those pieces
- Next adding values to the data.frames in tagR. This allowed for assigning attributes to sets of tagged points. Of course, not just attributes are possible. For example, each tagged set might be assigned a shape
to be implement during the iteration through the tagged matrix.
- Next was implemented the translation of a set of points defined by a tagged index.
- This was followed by the implementation of cloning of a set of points defined by a tag index. 
- Next deletion of a set of points defined by a tag index
- Next reshuffling the order of the tagged points. One use of this is to change the z-order of the presentation.

### Future development goals
- **History**: Currently ace can only backup to last commit. To allow to back up beyond last commit one way is
    + Add anchors for relevant data to update in the Ace editor 
    + If the user edit has occurred in the ace editor, freeze the point screen until a commit is made.
    + Upon point insertions/change/deletion update the ace editor using anchors to insert.
- Support for code without any pointR variables
- *Point Transfer Functions*: A framework for the user to process a set of points prior to commit. A use case might, a custom clip to grid,
or  reflect of set of points or duplicate at a given location, ... The idea is that when ready the user invokes
this to modify the *ptR list*.
- Multiple editor windows
    + Allow different ptR-windows to share points.
    + Edit pure R code
    + Edit snippets
    + Edit *point Transfer functions*.
- Possibly replace ptR$x, tagR$x by combining both into with tribbles? 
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