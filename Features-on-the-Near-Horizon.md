
## Enhanced tag operations

### Tag segment repositioning

Allow the points of a selected tag segment to be transformed and replaced in the matrix using:
1. rotation
2. translation
3. scaling

### Copy operation for tag segments 

Requires
1. selection of tag segment
2. copy

### Paste operation for tag segments

Requires
* selecting where to place that copy (use 0 index for at the begging). This could be either
1. inside the same matrix (df)
2. inside a different named matrix (& df)


If pasted within the tag set, copy the data frame row and insert with new tag index. back into the corresponding tag data.frame

If pasted into a different tag set, insert into its data.frame  the appropriate index (tag) and use the implied defaults.
