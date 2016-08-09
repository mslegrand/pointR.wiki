Welcome to the pointR wiki!

#Intro to pointR
pointR is envisioned as a bridge between a programming editor and a  paint-program.  
It is still in the infancy stage and has lots of room for improvement. 

### A development history
- The earliest version of pointR simply render points, and allowed them to be referenced as needed
- Next transforms was added, to allow reposition of objects. The downside is that this was done using
the transform=matrix, which does not support animation.
- Next tagging was introduced via tagR. Tagging of points presented a way break a matrix of points up into
pieces and iterate through those pieces
- Next adding values to the data.frames in tagR. This allowed for assigning attributes to sets of tagged points. Of course, not just attributes are possible. For example, each tagged set might be assigned a shape
to be implement during the iteration through the tagged matrix.
- Next was implemented the translation of a set of points defined by a tagged index.
- This was followed by the implementation of cloning of a set of points defined by a tag index. 
- Next deletion of a set of points defined by a tag index
- Next reshuffling the order of the tagged points. One use of this is to change the z-order of the presentation.

### Future development goals
- A framework for the user to process a set of points prior to commit. A use case might, a custom clip to grid,
or  reflect of set of points or duplicate at a given location, ... The idea is that when ready the user invokes
this to modify the ptR array.
- A framework to add custom controls to add compounds. One vision is a module that add a button, and when clicked, adds code at the cursor position for that compound (shape) and also could add to the ptR array points that define the compound.  For example, a consider a rectangle compound built two points for the corners. 
    + These ptR custom custom controls should be built using ***shiny modules***
    + The ***ptR-Modules*** will be loadable from a menu, and when loaded, register themselves for use by adding them to a menu
    + ***ptR-Modules will form the critical link for creating a drag&drop-like construction of plots***

 

Feel free to suggest, comment/and or contribute. 