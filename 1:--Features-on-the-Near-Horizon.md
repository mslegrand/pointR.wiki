## Edit History and Undo

Currently undo cannot go back any further than
- the last commit
- the last graphic operation (because of an implie internal commit)

What we would like is:
- undo go to go back as far as we want.
- an option to undo back to the last explicit commit.

## Multiple Edit/Graph windows

- To edit svgR, R , compounds snippets, preprocessing point code
- To allow linking of sets of points across different editors

## Enhanced tag operations

### Tag segment re-positioning (dragTag)

Allow the points of a selected tag segment to be transformed and replaced in the matrix using:

1. translation (done)
2. rotation
3. scaling

