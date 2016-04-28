# Current Design of ptR

## What is ptR?

ptR is a list of named matrices. 
* Each named matrix has 2 rows
* Each col represents a point
* Thus each matrix represents a sequence of points

## Why  ptR?
Needed somewhere convenient to keep the point arrays (aka matrices)
 
### Advantages to using the ptR List
* Easy to implement, ie. easy to locate in text

### Disadvantages to using the ptR List
* must prefix each point array with ptR
* looks stupid

## Alternatives to ptR?

Possibly using some kind of markers such as
``` 
# begin Points
  x=matrix(...)
  y=matrix(...)
# end Points
```

But since the demarcation is in the comments, this is too tempting for a user to inadvertently remove.

# tagR

## What is tagR?
a list of data.frames  tagging the indices of the corresponding points in ptR.

## Why is tagR?
The form tagR is follows the choice of using ptR as list of point-matrices. One role of tagR, is to 
tag a collections of points with a set of attributes, hopefully making the design palatable.



