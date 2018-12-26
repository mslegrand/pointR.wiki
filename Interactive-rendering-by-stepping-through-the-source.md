It would be nice to be able to step through the code and observe the sequence of rendering events as they occur.

Although on the face of it this behaviour is similar to the usual debugger/browser behaviour, the implementation needs to tweeking.  Before any rendering can occur, an svgR object must be created. So when stepping through
at each point we need to skip/delete any remaining portions of the R-call ( or SVG tree).
 