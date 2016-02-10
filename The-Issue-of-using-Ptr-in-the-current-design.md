# Current Design

## What is Ptr?

Ptr is a list of named matrices. 
* Each named matrix has 2 rows
* Each col represents a point
* Thus each matrix represents a sequence of points

## Why  Ptr?
Needed somewhere convenient to keep the point arrays (aka matrices)
 
### Advantages to using the Ptr List
* Easy to implement, ie. easy to locate in text

### Disadvantages to using the Ptr List
* must prefix each point array with Ptr
* looks stupid

## Alternatives to Ptr?

Possibly using some kind of markers such as
``` 
# begin Points
  x=matrix(...)
  y=matrix(...)
# end Points
```

But since the demarcation uses comments, this is too tempting for a user to inadvertently remove.
