
## Enhanced tag operations

### Tag segment repositioning

Allow the points of a selected tag segment to be transformed and replaced in the matrix using:

1. rotation
2. translation
3. scaling

### Copy operation for tag segments 

Requires

* selection of tag segment
* copy into some buffer

### Paste operation for tag segments

Requires

* selecting where to place that copy (use 0 index for at the begging). This could be either

  -  inside the same matrix (df)
  -  inside a different named matrix (& df)


If pasted within the tag set, copy the data frame row and insert with new tag index. back into the corresponding tag data.frame

If pasted into a different tag set, insert into its data.frame  the appropriate index (tag) and use the implied defaults.


### Reordering of Tag segments

Select a given tag segment and move its points within the array ptR$x and readjust the data.frame tagR$x to reflect that rearrangement

### Deletion of Tag segments

Select and delete a specified tag segment (both points and tag values) This means not only deleting the points from the ptR$x matrix, but also the tag values of tagR$x must be reassigned for all segments following the deleted segment. 
