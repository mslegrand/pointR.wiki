
= What is ptR?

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


## What is tagR?
a list of data.frames  tagging the indices of the corresponding points in ptR.

## Why tagR?
The form tagR is follows the choice of using ptR as list of point-matrices. The role of tagR, is to 
tag a collections of points with some values. For example, if we have 

    tagR=list(x= data.frame(tag=c(1,7), stroke=c('red','green'))

Then the points 1 and 7 of ptR$x  have been tagged, and we might interpret this as the lines from 1 to 6 are 
should a stroke of red and the lines from 7 on should be green. 

So hopefully, tagging with a set of attributes  makes the design process more palatable.


## Why not combine ptR and tagR 

One alternative is to make a list of named data.tables. 

A given data.table would consist of a pts column and columns for each attribute.
Each entry of a points column would consist of a set of points. So as an example,


(({(({
  list(
    x=data.table(
     pts=list( 
         matrix(c(c(100,100),c(200,300),c(300,200)),2), 
         matrix(c(c(40,100),c(500,300),c(600,200)),2)
     ),
     fill=c('red','green'),
     stroke=c('black','blue)
    ),
    y=data.table(
     pts=list( matrix(c(10,100),c(20,300),c(30,200)))
    )
  )
}))}))

